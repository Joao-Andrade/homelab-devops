# test_repo

Small Python web server (standard library only) used to test the CI pipelines, the
registries and the deployments.

It is the sample application of the article [9 - CI tools: Jenkins vs git runners](../../../../docs/9-CI_tools_jenkins_vs_git_runners.md).
The article explains how to prepare everything the pipelines need (tokens, Harbor robot accounts,
OpenBao AppRoles, runners) and how each CI tool is deployed. This README only describes the files of
this folder.

## Files

| File | What it is |
|---|---|
| `app.py`, `Dockerfile`, `.dockerignore` | The application and its image |
| `Jenkinsfile.simple`, `.gitlab-ci.yml.simple`, `.gitea/workflows/ci-simple.yaml` | Simple pipelines: run `hostname` in a container |
| `.gitlab-ci.yml.openbao_harbor`, `.gitea/workflows/ci-openbao-harbor.yaml`, `Jenkinsfile.gitea_openbao_harbor`, `Jenkinsfile.gitlab_openbao_harbor` | Pipelines that read credentials from OpenBao, build the image and push it to the registries |

## Using this folder

Copy the **contents** of this folder to a repository on Gitea and on GitLab, with the same name on both
(`pipeline_example` in the article, the Jenkinsfiles clone `pipeline_example`). Then rename or keep only
the pipeline files you want to run, because some files only work with a specific name:

- **GitLab CI** only reads `.gitlab-ci.yml`. Rename the file you want (for example `.gitlab-ci.yml.simple`) to `.gitlab-ci.yml`.
- **Gitea Actions** runs **every** file in `.gitea/workflows/` on each push. With both workflows in the folder, both run. Delete the one you don't want to test.
- **Jenkins** uses the "Script Path" of the job, so any `Jenkinsfile.*` name works. The `REPO_URL` in each Jenkinsfile needs to match the repository name and owner on your git servers.

| Endpoint | Response |
|---|---|
| `GET /health` | `{"status": "ok"}` while the server is running |
| `GET /status` | `{"status": "ok", "pod": "<name>"}` (the health plus the pod that answered) |

The name is the hostname: the pod name in Kubernetes, and the container id in Docker.

## Run locally

```bash
python3 app.py
curl http://localhost:8080/health
curl http://localhost:8080/status
```

## Docker

```bash
docker build -t test-repo:1.0 .
docker run --rm -d --name test-repo -p 8080:8080 test-repo:1.0
curl http://localhost:8080/health
curl http://localhost:8080/status
docker stop test-repo
```

## Changing the port

The server listens on port `8080` by default. Set the `PORT` environment variable to change it, **before** starting it.

```bash
# Locally
PORT=9090 python3 app.py

# Docker: set PORT and map the same port
docker run --rm -d --name test-repo -e PORT=9090 -p 9090:9090 test-repo:1.0
```

In Kubernetes, set it in the container spec of the Deployment before applying it, and use the same value in `containerPort` and in the Service `targetPort`:

```yaml
containers:
  - name: test-repo
    image: <registry>/<path>/test-repo:1.0
    env:
      - name: PORT
        value: "9090"
    ports:
      - containerPort: 9090
```

The image has `EXPOSE 8080`, but that is only documentation. The server uses `PORT`, so the container works on the new port without rebuilding.

## Why the image runs as a non-root user

The `Dockerfile` creates an unprivileged user (`app`, uid 10001) and runs the server as that user. If the app is compromised, the attacker doesn't get root inside the container, and clusters that enforce `runAsNonRoot` accept the image. The server uses a port above 1024, so it needs no root rights.

## CI pipelines

Two kinds of pipelines, for each CI tool. In every case, copy (or point the job to) the file you want to use: GitLab CI expects `.gitlab-ci.yml`, Gitea Actions reads every file in `.gitea/workflows/`, and Jenkins uses the script path set in the job.

### Simple: run `hostname` in a container

Runs `hostname` inside an `ubuntu` container as user 1000.

| CI tool | File |
|---|---|
| Jenkins | `Jenkinsfile.simple` (declarative pipeline with a Kubernetes agent) |
| GitLab CI | `.gitlab-ci.yml.simple` |
| Gitea Actions | `.gitea/workflows/ci-simple.yaml` |

Jenkins' `retries 2` is the `retry: 2` of the GitLab job. Gitea Actions has no job retry. The GitLab output is the pod name (Kubernetes executor), and the Gitea output is the container id (Docker-in-Docker).

### OpenBao + registries: build the image and push it

Each pipeline reads credentials from OpenBao (AppRole), builds the image from this repository and pushes it to the registry of its own git server and to Harbor. The image names are variables at the top of each file. The tag is the short commit id.

| CI tool | File | Pushes to |
|---|---|---|
| GitLab CI | `.gitlab-ci.yml.openbao_harbor` | GitLab registry, Harbor |
| Gitea Actions | `.gitea/workflows/ci-openbao-harbor.yaml` | Gitea registry, Harbor |
| Jenkins (Gitea repo) | `Jenkinsfile.gitea_openbao_harbor` | Gitea registry, Harbor |
| Jenkins (GitLab repo) | `Jenkinsfile.gitlab_openbao_harbor` | GitLab registry, Harbor |

What they have in common:

- **Build:** GitLab CI and Jenkins build with Kaniko (no Docker daemon, saves a tar without pushing). Note that the Kaniko project was archived by Google, so the image still works but is no longer updated. Gitea Actions builds with `docker build` in the runner's Docker-in-Docker.
- **Push:** `crane` pushes the tar. It runs against port `80` of each registry (`registry.gitlab.internal:80`, `gitea.internal:80`, `harbor.internal:80`) because the registries are plain HTTP. `crane` tries HTTPS first and Traefik answers on 443 with its default certificate, so without the explicit port it refuses the `http` token realm.
- **Secrets:** nothing is stored in the repository. The values come from OpenBao and are never printed (only lengths).
- **`*.internal` names:** job containers and agent pods don't resolve them, so each pipeline points them to a k3s node (`192.168.1.100`).
- **`crane` binary:** the Jenkins pipelines and the Gitea workflow copy it out of its image (`gcr.io/go-containerregistry/crane:debug`, binary at `/ko-app/crane`), because `github.com` was not reachable from those jobs. The `push-to-harbor` job of `.gitlab-ci.yml.openbao_harbor` still downloads it from GitHub, so it needs internet access from the job pod (or the same copy trick).

What each one needs:

| CI tool | Needs |
|---|---|
| GitLab CI | CI/CD variables `OPENBAO_ROLE_ID` and `OPENBAO_SECRET_ID`. The registry login uses the job token. The OpenBao and Harbor jobs only run on protected branches (`rules`), so the variables can be protected too. |
| Gitea Actions | Repository secrets `OPENBAO_ROLE_ID` and `OPENBAO_SECRET_ID`. The token of the Gitea registry (scope `write:package`) is read from OpenBao (`Gitea/gitea-runner-token`), because Gitea does not accept the workflow token there. The `permissions` block of the workflow is kept for completeness. The `upload-artifact` and `download-artifact` actions are on `v3`, as Gitea doesn't support `v4` yet. |
| Jenkins | A "Vault App Role Credential" with the ID `openbao-approle`, and the Jenkins plugin `hashicorp-vault-plugin`. |

OpenBao secrets read by the pipelines (the paths are case sensitive, in the KV v2 engine `homelab-secrets`):

| Secret | Keys | Read by |
|---|---|---|
| `Harbor/jenkins-robot` | `user`, `password` | Jenkins |
| `Gitea/jenkins-token` | `token` | Jenkins (Gitea repo) |
| `Gitlab/jenkins-token` | `token` | Jenkins (GitLab repo) |
| `Harbor/gitlab-runner-robot` | `user`, `password` | GitLab CI |
| `Harbor/gitea-runner-robot` | `user`, `password` | Gitea Actions |
| `Gitea/gitea-runner-token` | `token` | Gitea Actions |

Each CI tool logs in with its own AppRole (`jenkins-role`, `gitlab-ci-role` and `gitea-ci-role` in the article) with a read-only policy.

Gitea packages belong to the user or organization, not to the repository, so they show up in the owner's packages page. They are only listed in the repository after linking them by hand (package Settings > Link to repository).

### Jenkins connectivity test

`Jenkinsfile.connectivity` doesn't build anything. It clones the repository from Gitea and from GitLab, lists
the repositories of the Harbor project and reads the key names of an OpenBao secret (never the values), so it
is a quick way to confirm that the agent pods can reach everything before running the larger pipelines. Unlike
the other Jenkinsfiles it doesn't use the Vault plugin: it needs the Jenkins credentials `gitea-token`,
`gitlab-token`, `harbor-robot` and `openbao-approle` (type "Username with password"), as listed at the top of the file.
Adjust the `GITLAB_REPO` owner and `OPENBAO_SECRET` in the file before using it.

### Jenkins: triggering on push

A webhook only starts the build and doesn't carry the code, so the Jenkins pipelines clone the repository themselves (the default branch) and have `skipDefaultCheckout` enabled.

The simplest webhook needs no plugin. Jenkins asks for a CSRF crumb on anonymous POSTs, but not when the request is authenticated with a user and an API token (Jenkins > user > Security > API Token, the user needs Build permission on the job). In the webhook of the repository:

- **URL:** `http://jenkins.jenkins.svc.cluster.local:8080/job/<job-name>/build` (the in-cluster address, because Gitea and GitLab run in the cluster).
- **Header:** `Authorization: Basic <base64 of user:api-token>`. Generate the value with `printf 'user:api-token' | base64`. In GitLab it is a custom header; in Gitea it is the "Authorization Header" field.
- **Event:** push events.

Gitea and GitLab block webhooks to private addresses by default, so allow Jenkins:

- **Gitea:** `security.ALLOWED_HOST_LIST: "external,jenkins.jenkins.svc.cluster.local"` in `gitea.config` of the Gitea chart `values.yaml`. In Gitea 1.27 the `webhook` section is no longer accepted, and a leftover `[webhook]` in `/data/gitea/conf/app.ini` stops Gitea from starting.
- **GitLab:** Admin Area > Settings > Network > Outbound requests, add `jenkins.jenkins.svc.cluster.local` to "Local IP addresses and domain names that hooks and integrations can access". It is a setting kept in GitLab's database and not in the chart values.
