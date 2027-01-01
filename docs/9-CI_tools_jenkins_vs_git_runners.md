# Introduction

Now that I have git servers, a secrets manager and an image registry, I can start working on the CI part of my pipeline. In this article I will deploy three CI options and compare them to decide which one suits best my homelab: Jenkins, GitLab Runner (which executes the GitLab CI pipelines) and the Gitea Actions runner (which executes the Gitea Actions workflows).

A CI (Continuous Integration) tool is a very important part of a CI/CD pipeline. Every time someone pushes a change to a repository, it is responsible for at least checking out the code, building it, testing it, creating the container image and pushing it to the registry. Check the first article [1-Architecture_and_hardware (CI options)](./1-Architecture_and_hardware.md#ci-continuous-integration-so-when-a-new-commit-is-done-on-the-repos-the-workflow-runs) for the reasons of each choice, but here is the overview:

 - Jenkins
   - Industry standard, has a lot of plugins and it is very good for CI/CD.
   - Independent of the git server
 - Gitlab CI and GitLab Runner
   - Already part of GitLab, so it integrates well with Gitlab, both the repository and the registry
   - Uses Gitlab Runners to run the jobs
 - Gitea Actions and the Gitea runner
   - Same reason as GitLab, since it already has a registry and a git server, why not use the CI tool as well
   - Workflow and syntax is very similar to Github Actions, so it should be easy to move from Github repos to Gitea repos.

## What I will compare in this article

To compare the three CI tools, I will compare the following:

 - Resource consumption (CPU and memory) when idle
 - How simple it is to write the pipeline for the same simple example
 - How jobs are executed. How many pods does each one create to run the job?
 - Integration with Gitlab, Gitea, and Harbor
 - Create a simple CI pipeline that, from a repository on both Gitea and Gitlab, checks out the code, builds an image and pushes to the registry, while fetching the credentials from OpenBao

Whichever CI tool I choose, it will be part of my complete CI/CD pipeline that I will create in the [12 - CI/CD](./12-CICD.md) article.

# Pre-requisites

There are a few actions needed before deploying the CI tools:

 - Preparing the Reverse Proxy LXC (only Jenkins needs it, as the runners have no web UI)
 - Preparing the hosts file
 - Enable Gitea actions on the Gitea Helm Chart
 - Adding Jenkins kubernetes service url to Gitlab and Gitea allowed urls for webhooks
 - Creating the admin secret for Jenkins
 - Creating Gitea and Gitlab tokens for Jenkins and one for Gitea Runner
 - Creating Harbor robot accounts for each CI tool
 - Creating OpenBao approles for each CI tool
 - Placing the tokens and robot accounts on OpenBao
 - Preparing a simple repository on Gitlab and Gitea for CI

## Preparing Reverse Proxy LXC so Jenkins is accessible

Like on the previous articles, I need to update the reverse proxy configuration to access the Jenkins web UI. The config is on [infrastructure/ansible/playbooks/update-reverse-proxy-config.yaml of my homelab](https://github.com/Joao-Andrade/homelab-devops/blob/v9/infrastructure/ansible/playbooks/update-reverse-proxy-config.yaml) and the new url will be:

 - http://jenkins.internal

To apply the change to the reverse proxy, I executed the following command from the `management-node`, with the repository cloned:

```bash
# cd into infrastructure/ansible/playbooks
ansible-playbook update-reverse-proxy-config.yaml
```

## Preparing the hosts file

The computer that will access Jenkins needs the new hostname in its `/etc/hosts` file, if on a Mac or Linux machine. For windows it may be a different method. Appended it to the line that already points to the reverse proxy IP:

```bash
192.168.1.81 jenkins.internal
```

## Enable Gitea actions on the Gitea Helm Chart

To enable Gitea actions, I need to update the Gitea Helm Chart configuration to include the `actions` section. I did this by editing the values file, [`infrastructure/helm-charts/source-control/gitea/values.yaml`](https://github.com/Joao-Andrade/homelab-devops/blob/v9/infrastructure/helm-charts/source-control/gitea/values.yaml), and add the following:

```yaml
gitea:
  gitea:
    config:
      actions:
        ENABLED: true
```

After editing the file, on the `management-node`, with the repository cloned, I updated the helm chart:

```bash
cd infrastructure/helm-charts/source-control/gitea
helm upgrade gitea . --kubeconfig ~/.kube/homelab_cluster01 --namespace gitea
```

## Adding Jenkins kubernetes service url to Gitlab and Gitea allowed urls for webhooks

One thing that both Gitea and Gitlab do not allow is to create a webhook to an internal URL or on the local network. On this case I will use the jenkins service url, which is `http://jenkins.jenkins.svc.cluster.local:8080`. In order for both to allow this to happen, I need to do some configuration on both git servers.

### Configuring Jenkins url on Gitlab

To allow this on Gitlab, I accessed the admin settings on the top right. Then on the side menu, clicked on `Settings`->`Network` and then `Outbound requests`. I added the `jenkins.jenkins.svc.cluster.local` domain to the `Local IP addresses and domain names that hooks and integrations can access`.

![Gitlab outbound requests](./images/9-ci-1.png)

### Configuring Jenkins url on Gitea

For Gitea, adding this configuration requires editing Gitea's Helm chart values file. Check the values file on my [homelab repository](https://github.com/Joao-Andrade/homelab-devops/blob/v9/infrastructure/helm-charts/source-control/gitea/values.yaml). The change to the values file is:

```yaml
gitea:
  gitea:
    config:
      security:
        ALLOWED_HOST_LIST: "external,jenkins.jenkins.svc.cluster.local"
```

Then from the `management-node`, with the repository cloned, I applied the changes:

```sh
cd infrastructure/helm-charts/source-control/gitea
helm upgrade gitea . --kubeconfig ~/.kube/homelab_cluster01 --namespace gitea
```

## Creating the admin secret for Jenkins

In order to access Jenkins, it is necessary to have some admin account. This can be achieved on two ways. The simple one, that I do not recommend, is setting it on the values file of the Chart, [Jenkins helm chart folder on my repository](https://github.com/Joao-Andrade/homelab-devops/tree/v9/infrastructure/helm-charts/argo-deploys/stateful/ci/jenkins). The values on the values file are:

```yaml
jenkins:
  controller:
    admin:
      createSecret: true
      username: "admin"
      # REPLACE the placeholder before deploying
      password: "<set-a-password>"
```

The other option, is to create manually a Kubernetes secret on the cluster, that will contain the credentials. That way, the credentials are not stored on git, even by mistake.

To create the secret, on the management node:

```bash
kubectl create namespace jenkins --kubeconfig ~/.kube/homelab_cluster01
# REPLACE the placeholder before deploying
kubectl create secret generic jenkins-admin -n jenkins --kubeconfig ~/.kube/homelab_cluster01 \
  --from-literal=jenkins-admin-user=admin \
  --from-literal=jenkins-admin-password=<password>
```

On the values file of the [Jenkins helm chart](https://github.com/Joao-Andrade/homelab-devops/tree/v9/infrastructure/helm-charts/argo-deploys/stateful/ci/jenkins/values.yaml), the following need to be set:

```yaml
jenkins:
  controller:
    admin:
      createSecret: false
      existingSecret: jenkins-admin
      userKey: jenkins-admin-user
      passwordKey: jenkins-admin-password
```

Then when Jenkins is deployed, it will read from that secret.

## Gitea and Gitlab tokens for Jenkins and one for Gitea Runner

In order for Jenkins to connect to Gitea's and Gitlab's repositories and registries, it needs to have the necessary credentials and permissions to access them. So, I need to create tokens for each one.

Another issue I found was that Gitea registry does not allow the Gitea Runner to push images to the registry by default, so I needed to have a workaround for that. The solution is simple though. I need to create a token to use with the Runner.

To create access tokens on both Gitlab and Gitea, I followed the same approach I did on a previous article about deploying both git servers and [created an access token for each](./5-Git_gitlab_vs_gitea.md#getting-gitlab-and-gitea-access-tokens).

I created the following Access tokens:

| Git server | Access token name | Permissions |
| --- | --- | --- |
| Gitea | jenkins-token | Repository -> read and write, Packages -> read and write |
| Gitea | gitea-runner-token | Packages -> read and write |
| Gitlab | jenkins-token | Read_repository, write_repository, read_registry, write_registry, api, read_api |

## Harbor robot accounts for each CI tool

In order for each CI tool to access Harbor to either pull or push images, it is necessary to create three Harbor robot accounts, one for Gitlab Runner, one for Gitea Runner and one for Jenkins. To do that, I followed the steps I wrote on the previous article about the registries on how to [create a Harbor robot account](./8-Registry_harbor_vs_git_registries.md#creating-a-robot-account).

I created the robot accounts:
 - robot$homelab-registry+gitlab-runner
 - robot$homelab-registry+gitea-runner
 - robot$homelab-registry+jenkins

Each of them has the permissions:
 - Artifact -> List and read
 - Repository -> List, push, pull and read
 - Tag -> Create and list

## OpenBao approles for each CI tool

Because each CI tool needs to access external services on the cluster, for example, to the registry, it is necessary to have credentials. Instead of having those credentials hardcoded in the pipeline or in the CI tool configuration, I will use OpenBao to store the credentials. That way, the secrets and credentials are centralized and everything that needs a credential can just fetch from there and if a credential changes, I just need to update on Openbao instead of on all the necessary tools or pipelines.

This means that I need to create an OpenBao approle for each CI tool, Gitea CI, GitLab CI and Jenkins. To do that, from the management node, access OpenBao container (the CLI binary is `bao`):

```bash
# Enter OpenBao container
kubectl --kubeconfig ~/.kube/homelab_cluster01 -n openbao exec -it openbao-0 -- /bin/sh

# Export BAO_TOKEN
export BAO_TOKEN="<token>"

#---- Jenkins app role ----
# Create AppRole - read only policy
bao write auth/approle/role/jenkins-role token_policies=read-homelab-secrets token_ttl=1h token_max_ttl=4h
# Show role id
bao read auth/approle/role/jenkins-role/role-id
# Generate secret id
bao write -f auth/approle/role/jenkins-role/secret-id

#---- Gitea app role ----
# Create AppRole - read only policy
bao write auth/approle/role/gitea-ci-role token_policies=read-homelab-secrets token_ttl=1h token_max_ttl=4h
# Show role id
bao read auth/approle/role/gitea-ci-role/role-id
# Generate secret id
bao write -f auth/approle/role/gitea-ci-role/secret-id

#---- GitLab app role ----
# Create AppRole - read only policy
bao write auth/approle/role/gitlab-ci-role token_policies=read-homelab-secrets token_ttl=1h token_max_ttl=4h
# Show role id
bao read auth/approle/role/gitlab-ci-role/role-id
# Generate secret id
bao write -f auth/approle/role/gitlab-ci-role/secret-id
```

## Placing the tokens and robot accounts on OpenBao

Now that I have the tokens and robot accounts, I need to place them on OpenBao so the CI tools can fetch them when needed.

To do that I will create the following secrets on OpenBao:

  - Gitea/jenkins-token
    - token: <token>
  - Gitea/gitea-runner-token
    - token: <token>
  - Gitlab/jenkins-token
    - token: <token>
  - Harbor/jenkins-robot
    - user: <user>
    - password: <password>
  - Harbor/gitea-runner-robot
    - user: <user>
    - password: <password>
  - Harbor/gitlab-runner-robot
    - user: <user>
    - password: <password>

To create those secrets, on OpenBao, I accessed the previously created secret engine `homelab-secrets` and clicked on the `create-secret` button. Check my [previous article about deploying OpenBao](./7-Secrets_openbao.md#deploying-openbao-on-my-homelab) to check how I created the secret engine and a secret on it.

![OpenBao create secret](images/9-ci-2.png)

## Preparing a simple repository on Gitlab and Gitea for CI

In order to actually experiment and check which CI tool is better for my homelab, I will create a repository with some python code. The objective is that the CI tool will connect to the repository and whenever there is a change on the repository, it will build the image and push it to the registries.

I will create the same repository on both Gitea and Gitlab, because I will only use Gitea Actions with Gitea and Gitlab Runners with Gitlab. Jenkins will work with both repos.

The repository will contain the files I have on a sub folder of my [homelab repository](https://github.com/Joao-Andrade/homelab-devops/tree/v9/scripts/management-node/testing-apps/ci/test_repo) under the path `scripts/management-node/testing-apps/ci/test_repo`. So I just created a repository on both Gitea and Gitlab and copied the contents of the folder.

For both Gitea and gitlab, to create a new repository, clicked on the plus symbol and selected new repository. Then entered the project name and description and clicked create repository. For my comparison, the repository has the same name on both git servers, `pipeline_example`.

Gitea new project page:

![Gitea new project page](images/9-ci-3.png)

Gitlab new project page:

![Gitlab new project page](images/9-ci-4.png)

# Deploying the CI tools on my Homelab

Like for the previous articles and deployments, I will use ArgoCD to deploy the CI tools, so I just need to copy each folder with the helm chart to the repository that ArgoCD is watching. All the charts, except for Gitlab runner, are in my [homelab repository](https://github.com/Joao-Andrade/homelab-devops/tree/v9/infrastructure/helm-charts/argo-deploys), under a `ci` category folder, and each one is a wrapper chart around the official one, with a `Chart.yaml` that references it and a `values.yaml` with the values I override.

Jenkins is deployed as a stateful application (`infrastructure/helm-charts/argo-deploys/stateful/ci/jenkins`), because everything that matters is stored in the Jenkins home (jobs, build history, configuration), so it is persistent to avoid any mistake on git to delete it. Gitea Runner is a stateless application (`infrastructure/helm-charts/argo-deploys/stateless/ci/gitea-runner`), because it does not need to have anything persistent. As of Gitlab runner, I could do the same as Gitea Runner, but since the Gitlab's Helm chart (`infrastructure/helm-charts/source-control/gitlab`) has the possibility to configure a Gitlab Runner, I decided to go that way for simplicity.

## Jenkins

### Creating the Jenkins helm chart

The Jenkins project has an [official helm chart](https://github.com/jenkinsci/helm-charts). My chart on my [homelab repository](https://github.com/Joao-Andrade/homelab-devops/tree/v9/infrastructure/helm-charts/argo-deploys/stateful/ci/jenkins) is based on that and then I override some values. As is, the Helm chart deploys Jenkins without any executors (builds run on Kubernetes agents), the admin credentials can be either from an existing Secret or from variables on values file, it has no TLS, is accessed through `http://jenkins.internal` and installs the Vault plugin so it can define job variables from OpenBao's secrets.

### Deploying Jenkins on the kubernetes cluster

First, I created the namespace and the admin Secret. Check the [Creating the admin secret for Jenkins](#creating-the-admin-secret-for-jenkins) section.

Then copied the [Jenkins folder with the helm chart](https://github.com/Joao-Andrade/homelab-devops/tree/v9/infrastructure/helm-charts/argo-deploys/stateful/ci/jenkins) to the repository that ArgoCD is watching. For my homelab, as it is stateful, I copied it to Gitlab's repository, to `infrastructure/helm-charts/argo-deploys/stateful/ci/jenkins`. ArgoCD will notice the folder and deploy it on the cluster.

Once deployed, confirm the pods are running on the cluster. Jenkins downloads its plugins when it starts, so the first start can take a few minutes:

```bash
kubectl --kubeconfig ~/.kube/homelab_cluster01 get pods -n jenkins
```

### Accessing Jenkins

On the browser, accessed Jenkins through the URL `http://jenkins.internal`. To login I used the credentials created by the secret mentioned on the previous section.

![Jenkins login](./images/9-ci-5.png)

### Creating a simple pipeline on Jenkins
 
To confirm that Jenkins is working, I will create a simple pipeline on Jenkins that uses a pod to execute the pipeline. On Jenkins, to create a new `Pipeline`, clicked on the `New Item` at the top left corner.

![Jenkins new pipeline](./images/9-ci-6.png)

Then on the pipeline creation page, selected `Pipeline` as the item type, entered `pipeline_example` as the name and clicked `OK`.

![Jenkins new pipeline page](./images/9-ci-7.png)

On the pipeline configuration page, I left most of the default values, except for the pipeline definition, which I selected one of the templates `Declarative (kubernetes)`. This pipeline, when executed, creates a pod on the cluster and executes the command `hostname`, which outputs to the console the pod name. This way, I make sure Jenkins can start pods on the cluster to execute pipelines.

![Jenkins pipeline configuration page](./images/9-ci-8.png)

When the pipeline is created, clicked on the `Build Now` button on the left side panel. After the build started, a new entry appears on the `Build` section to the left side panel.

![Jenkins pipeline run](./images/9-ci-9.png)

To check the output, clicked on that entry and then on `Console Output` to see the logs. The logs of the pipeline shows that the pod was created and outputs the hostname, which is the pod name.

![Jenkins pipeline run console output](./images/9-ci-10.png)

## GitLab Runner

For Gitlab Runners, there are two ways I can create them on the cluster.

I could use a Helm chart based on the [official helm chart for Gitlab Runner](https://docs.gitlab.com/runner/install/kubernetes/) and be it independent from Gitlab Helm chart. That way, every change to Gitlab Runner's configuration or Gitlab's configuration, will be updated independently. 

Another way, is using the Gitlab Helm Chart used to deploy Gitlab on the cluster. On the values file, there is the option to create the runners automatically. It is a simpler approach, but the downside is that if I want to change some configuration on the runner, I have to update the Gitlab Helm chart, which causes some downtime on Gitlab.

For simplicity, I chose the second approach, unless I decide later that I want to use Gitlab as the git server and Gitlab Runners as the CI tool.

### Deploying the GitLab Runner on the kubernetes cluster

To enable the Runner, I did the following changes to the values file, which is located on `infrastructure/helm-charts/source-control/gitlab/values.yaml` of my [Homelab repository](https://github.com/Joao-Andrade/homelab-devops/tree/v9/infrastructure/helm-charts/source-control/gitlab/values.yaml):

```yaml
gitlab:
  .
  .
  .
  gitlab-runner:
    install: true

    # Connect through the internal service
    gitlabUrl: http://gitlab-webservice-default.gitlab.svc.cluster.local:8181/

    # Max number of jobs running at the same time.
    # Each job is a pod, so for a homelab doesn't need much.
    concurrent: 2

    # Create the RBAC resources for the runner.
    rbac:
      create: true

    runners:
      config: |
        [[runners]]
          # Jobs clone the repository through the internal service.
          clone_url = "http://gitlab-webservice-default.gitlab.svc.cluster.local:8181"
          [runners.kubernetes]
            namespace = "{{.Release.Namespace}}"
            image = "alpine:3.20"
            privileged = false
            [[runners.kubernetes.host_aliases]]
              ip = "192.168.1.100"
              hostnames = ["gitlab.internal", "harbor.internal", "openbao.internal", "registry.gitlab.internal"]

    resources:
      requests:
        cpu: 50m
        memory: 64Mi
      limits:
        cpu: 200m
        memory: 128Mi
```

Because the runner is part of the GitLab Helm chart, deploying it means upgrading the GitLab release. From the `management-node`, inside the GitLab chart folder:

```bash
cd infrastructure/helm-charts/source-control/gitlab
helm upgrade gitlab . --kubeconfig ~/.kube/homelab_cluster01 --namespace gitlab
```

This restarts some GitLab pods, so GitLab is unavailable for a few minutes. Confirm the runner pod is running by running the command below on the `management-node`:

```bash
kubectl --kubeconfig ~/.kube/homelab_cluster01 get pods -n gitlab | grep runner
```

If it is running, to confirm on Gitlab UI that the runner appears as online on GitLab, I navigated to `Admin` button on the top left and then clicked on `CI/CD` -> `Runners` from the left menu.

![GitLab runner online](./images/9-ci-11.png)

### Creating a simple pipeline on GitLab

Since I already created a sample repository on GitLab to test it out (check [Preparing a simple repository on Gitlab and Gitea for CI](#preparing-a-simple-repository-on-gitlab-and-gitea-for-ci)), I just need to create a `.gitlab-ci.yml` file on the repository. The pipeline of my simple example is similar to the one used on [Jenkins](#jenkins), meaning that it starts a pod with the same image and outputs the hostname.

```yaml
stages:
  - main

main:
  stage: main
  image:
    name: ubuntu
    kubernetes:
      user: "1000"
  retry: 2
  script:
    - hostname
```

When the file is uploaded to the repository, the pipeline starts automatically. To check the pipelines on the repository, I navigated to the `Build -> Pipelines` link on the left menu.

![GitLab pipeline run](./images/9-ci-12.png)

Then to check the output, clicked on the stages to show all the stages and clicked on the one I wanted to see the details of the job.

![GitLab pipeline run console output](./images/9-ci-13.png)

## Gitea Runner

The Gitea Runner project has an [official Gitea Actions Runner Helm chart](https://gitea.com/gitea/helm-actions). My chart on my [homelab repository](https://github.com/Joao-Andrade/homelab-devops/tree/v9/infrastructure/helm-charts/argo-deploys/stateless/ci/gitea-runner) is based on that and then I override some values. The relevant information to notice is:

 - It connects to Gitea through the internal service (`gitea-http.gitea.svc.cluster.local:3000`).
 - The registration token comes from an existing Secret `gitea-runner-token`.
 - The runner pod has two containers: the runner itself and a Docker-in-Docker sidecar, which is the one that runs the job containers. The Docker-in-Docker container runs privileged, which is a security trade-off that I accept on a homelab, but that should be reevaluated on a production environment.
 - Like on the GitLab Runner, the host aliases so the job containers can resolve the `*.internal` names.
 - Resource requests and limits for both containers.

### Creating the registration token secret

The runner registration token is not stored on the values file, so it is not on git. In order for the runner to know the registration token, it needs to be a secret on the cluster.

To fetch the token, on Gitea, clicked on the profile icon on the top left corner and clicked on `Site Administration`.

![Gitea site administration button](./images/9-ci-14.png)

Then on the left side menu, clicked on `Actions` -> `Runners`. On the page near the top to the right, should appear a button `Create new runner` if clicked there, should appear the registration token.

![Gitea runners page](./images/9-ci-15.png)

Then from a computer with access to the cluster, created the namespace and the Secret:

```bash
kubectl create namespace gitea-runner --kubeconfig ~/.kube/homelab_cluster01

kubectl create secret generic gitea-runner-token -n gitea-runner --kubeconfig ~/.kube/homelab_cluster01 \
  --from-literal=runner-token=<registration-token>
```

### Deploying the Gitea Actions runner on the kubernetes cluster

To deploy the Gitea Actions Runner Helm chart, I copied the [Gitea Runner folder with the helm chart](https://github.com/Joao-Andrade/homelab-devops/tree/v9/infrastructure/helm-charts/argo-deploys/stateless/ci/gitea-runner) to the repository that ArgoCD is watching. For my homelab, since it is stateless application, I copied it to Gitea's repository, to `infrastructure/helm-charts/argo-deploys/stateless/ci/gitea-runner`. ArgoCD will notice the folder and deploy it on the cluster.

Once deployed, confirm the pods are running on the cluster:

```bash
kubectl --kubeconfig ~/.kube/homelab_cluster01 get pods -n gitea-runner
```

### Creating a simple workflow on Gitea

Since I already created a sample repository on Gitea to test it out (check [Preparing a simple repository on Gitlab and Gitea for CI](#preparing-a-simple-repository-on-gitlab-and-gitea-for-ci)), I just need to create a `.gitea/workflows/ci-simple.yaml` file on the repository. The workflow of my simple example is similar to the one used on [Jenkins](#jenkins) and [GitLab Runner](#gitlab-runner), meaning that it starts a pod with the same image and outputs the hostname.

```yaml
name: main
on: [push]

jobs:
  main:
    runs-on: ubuntu-latest
    container:
      image: ubuntu
      options: --user 1000
    steps:
      - name: Main
        run: hostname
```

To check the pipeline or workflow status, on the repository page, clicked on the `Actions` tab. There it is possible to see all the workflows and their status.

![Gitea Actions workflow run](./images/9-ci-16.png)

From the list, I clicked on the one I wanted to see the details of the job. From the page, it is possible to see each stage of the workflow and if clicked on any of them, it is possible to see the console output of the job.

![Gitea Actions workflow run console output](./images/9-ci-17.png)

# Comparing the CI tools

In this section I will describe the comparison of the three CI tools. I will compare the resource consumption of each one when idle, create a workflow for each that builds and pushes an image to the registry, while fetching credentials from OpenBao, for example to push to Harbor. I will also take into consideration the complexity of each pipeline or workflow and how easily it integrates with the different registries and git servers (GitLab Runner -> Gitlab, Harbor and Openbao; Gitea Actions Runner -> Gitea, Harbor and Openbao; and Jenkins -> Gitlab, Gitea, Harbor and Openbao).

## Resource consumption

To compare the resource consumption, when Idle, I let Jenkins, Gitlab Runner and Gitea Actions Runner applications running for 1 hour. This doesn't tell much about the performance, as they are idle, but it is interesting to understand how much resources it consumes from the cluster when there is no pipeline or workflow to execute. Since all of them have resource limits configured for when a pipeline or workflow is running, it is not necessary to compare that. To get the resource consumption of the CI tools, I ran the following command from the `management-node`:

```bash
kubectl top pods -A --kubeconfig ~/.kube/homelab_cluster01
```

This returns the memory and CPU usage by all pods on the cluster. Regarding the CI tools, here are the results:

| CI Tool | Pod | CPU (cores) | Memory (Mi) |
|----------|-----|-------------|-------------|
| Gitea Runner | gitea-runner-runner-0 | 2m | 86Mi |
| Gitlab Runner | gitlab-gitlab-runner-xxxx-xxxx | 9m | 25Mi |
| Jenkins | jenkins-0 | 2m | 747Mi |

As it is possible to see, Jenkins consumes way more memory than Gitea Runner or Gitlab Runner, but that is not surprising, as Jenkins is a full application while Gitea Runner and Gitlab Runner are only the runners of each git server. As for each Git runner, I am surprised that Gitea Runner consumes more memory than Gitlab Runner. The better comparison with Jenkins would be against both Git runners and git Servers, although that would not be entirely fair as well, because they serve different purposes, while having a part dedicated to running pipelines.

Since I already have the resource consumption of Gitlab and Gitea from the previous article about [Comparing Gitlab vs Gitea](./5-Git_gitlab_vs_gitea.md#resource-consumption-baselines), I can estimate how much resources each Git consumes with its Runner (I could use the last article where I have the consumption of each Git server with the registry enabled, but because it is possible that I use Harbor instead, I need to compare them without the registry enabled).

| Tool | CPU (cores) | Memory (Mi) |
|----------|-------------|-------------|
| Gitea and Gitea Runner | 10m | 207Mi |
| Gitlab and Gitlab Runner | 150m | 3108Mi |
| Jenkins | 2m | 747Mi |

Now the results are a bit different. Gitlab consumes way more resources than Gitea and Jenkins, while Gitea continues to be the most resource-efficient package. But that does not decide anything, next I need to compare how easy it is to create pipelines or workflows, the steps to integrate with the git servers and their registries (for Jenkins), Harbor registry and OpenBao and which tool has the better experience, for my homelab.

## Simple workflow on each tool

On the previous section about [Deploying each CI tool on the cluster](#deploying-the-ci-tools-on-my-homelab), I created a simple workflow that runs a pod with the same image and outputs the hostname. Because it is a very simple workflow, all of them were relatively easy to configure.

## How many pods each workflow / pipeline creates

This is completely configurable when deploying each Runner and Jenkins, meaning a pipeline can start one or more pods, depending on the configuration that can be changed on the Helm chart values file of each CI tool. But for my homelab I defined the following:
 - Jenkins: one pod per job
 - Gitlab Runner: one pod per job
 - Gitea Actions Runner: Job containers inside the runner Pod Docker in Docker

## Integration with other tools

On this section I will explain the steps necessary to integrate each CI tool to other tools on the cluster. This means that Jenkins needs to be able to connect to Harbor, OpenBao and Gitlab's and Gitea's repositories and registries. Gitlab Runner and Gitea Actions Runner need to be able to connect to Harbor, OpenBao and the respective Gitlab/Gitea's repositories and registries.

To facilitate this section, on the [Pre requisites](#pre-requisites) section, I already prepared OpenBao's approles and Harbor's robot accounts for each CI tool as well as Gitlab and Gitea tokens for Jenkins to access their repositories and registries.

The next thing needed to do on each CI tool is prepare the credentials to connect to OpenBao so they can fetch the necessary secrets to connect to the registries or the git servers, if necessary. It is also necessary to create an API token on Jenkins to use on Gitea and Gitlab when configuring the webhooks so they can start Jenkins pipelines when a push is made to their repositories.

### Configuring OpenBao approle credentials on Gitlab CI

In order to Gitlab to connect to OpenBao, I need to create a secret on Gitlab that contains the necessary credentials to connect to OpenBao. This secret can be either global to every project or group, or specific to a project or group. I will use the previously created repository (check section about [preparing a simple repository for CI](#preparing-a-simple-repository-on-gitlab-and-gitea-for-ci)) and add the secrets specific for that project.

On Gitlab, on the repository page, on the side menu, clicked on `Settings`->`CI/CD`. On the page, on the `project variables`section, clicked on `Add variables` to add two variables, `OPENBAO_ROLE_ID` and `OPENBAO_SECRET_ID`.

![Gitlab project secrets](./images/9-ci-18.png)

### Configuring OpenBao approle credentials on Gitea CI

Similar to Gitlab, Gitea needs to have the credentials to connect to OpenBao and I will define the secrets at the repository level (check section about [preparing a simple repository for CI](#preparing-a-simple-repository-on-gitlab-and-gitea-for-ci)). To do that, on the repository page, clicked on `Settings` tab. On the page, on the side menu, clicked on `Actions`->`Secrets` section. On the page, clicked on `Add secret` to add two variables, `OPENBAO_ROLE_ID` and `OPENBAO_SECRET_ID`.

![Gitea actions variables](./images/9-ci-19.png)

### Configuring OpenBao approle credentials on Jenkins

In order for Jenkins to fetch secrets from OpenBao during any pipeline, it is necessary to configure the credentials on Jenkins. To do that, on Jenkins, I clicked on `Manage Jenkins` at the left side panel, then  clicked on `Credentials` under the `Security` sub section.

![Jenkins manage credentials](./images/9-ci-20.png)

On the credentials page, I clicked on `Add Credentials` at the top right corner and selected the `Vault App Role Credential`.

![Jenkins add credentials](./images/9-ci-21.png)

Then filled the Role Id and Secret Id from the secret created earlier on the pre requisites section about [creating OpenBao approles for each CI tool](#openbao-approles-for-each-ci-tool).

![Jenkins credentials creation](./images/9-ci-22.png)

### Configuring Jenkins API tokens for Gitea and Gitlab webhooks

In order to Gitea and Gitlab to notify Jenkins about new pushes to their repositories, it is necessary to create an API token on Jenkins. To do that, on Jenkins, I clicked on `Manage Jenkins` at the top right corner, then  clicked on `Security`->`Users`.

![Jenkins settings menu](./images/9-ci-23.png)

I could create a new user, that would serve as a service account for each Git server, but for simplicity, I will use the admin user. But if on a company, I would create a user for each purpose and not use the admin account.

On the admin user page, clicked on the `Security` on the side menu. On the page there is the option to add a new token. I created two, `gitea-token` and `gitlab-token`. 

![Jenkins API token](./images/9-ci-24.png)

## Workflow that builds and pushes images to registry

On this section, I will create a pipeline for each CI tool that will build an image and push to the registry. What each pipeline or workflow will do is:

  - Fetch necessary credentials from OpenBao
  - Build the image from the respective repository (Gitlab Runner for Gitlab repo, and Gitea Actions Runner for Gitea repo, and Jenkins will have a pipeline for each)
  - Push the image to respective registry (Gitlab Registry or Gitea Registry) and Harbor registry (Jenkins pushes to all registries)

This is a nice pipeline that should put everything together so far, except for the deploy part, which I will do on a later article, as there are still some subjects I want to explore, namely the code scanning and security side of things.

### Gitlab Runner workflow

Creating a Gitlab pipeline that uses OpenBao, the Gitlab registry and Harbor was not difficult and I felt it was quite straightforward. I just need to create a `.gitlab-ci.yml` file on the root folder of the [repository created on the pre-requisites section](#preparing-a-simple-repository-on-gitlab-and-gitea-for-ci) and added the necessary steps. Check the code on my [Github homelab repository](https://github.com/Joao-Andrade/homelab-devops/blob/v9/scripts/management-node/testing-apps/ci/test_repo/.gitlab-ci.yml.openbao_harbor).

When the pipeline runs on the repository, it is possible to check its status and jobs on the Gitlab UI on the left side menu under `CI/CD -> Pipelines`.

![Gitlab pipeline](./images/9-ci-25.png)

Then if clicked on the `status` of the pipeline, it is possible to see the jobs and its status.

![Gitlab jobs](./images/9-ci-26.png)

From there I can click on any job and see the logs.

I also confirmed on Gitlab container registry and Harbor that the image was pushed to both.

![Gitlab CI push image to Gitlab registry](./images/9-ci-27.png)

![Gitlab CI push image to Harbor registry](./images/9-ci-28.png)

In my opinion, creating and checking the status and logs of a pipeline is very straightforward and since it allows to use any image to do a step, it can be very flexible.

### Gitea Actions Runner workflow

Similar to Gitlab workflow, creating a Gitea actions was not complicated. The difference from Gitlab is that the workflow file lives in the `.gitea/workflows` folder in the repository, which means I can separate different workflows on different files, which I think could give some teams more flexibility. For example, if there is a monorepository with different applications on there, there could be a workflow file for each application.

To create a workflow for Gitea Actions, I created a file `.gitea/workflows/ci-openbao-harbor.yaml` on the [repository created on the pre-requisites section](#preparing-a-simple-repository-on-gitlab-and-gitea-for-ci). Check the code on my [Github homelab repository](https://github.com/Joao-Andrade/homelab-devops/blob/v9/scripts/management-node/testing-apps/ci/test_repo/.gitea/workflows/ci-openbao-harbor.yaml).

When the workflow is triggered by pushing a change to the repository, the job runs. On the repository page I can check its status by clicking on the `Actions` tab.

![Gitea actions](./images/9-ci-29.png)

Then if clicked on the job, I can see the details of the workflow, including all the steps.

![Gitea actions steps](./images/9-ci-30.png)

To see the logs of a step, just clicked on the step.

![Gitea actions steps logs](./images/9-ci-31.png)

Unlike for Gitlab, when the image is pushed, it is associated to the owner, instead of the repository. This means that in order to check if the image was pushed to Gitea, I need to check the user's package page and not the repository's package page, although it is possible to link the image to a repository on the package page.

![Gitea Actions package manually linked](./images/9-ci-32.png)

Personally, I like more the idea of the image being associated to the repository, but I understand the reason behind Gitea's way. For Gitea, a package belongs to an owner, either a user or an organization and that package can have multiple repositories associated with it.

As for Harbor, the image is pushed as expected.

![Gitea Actions push image to Harbor registry](./images/9-ci-33.png)

### Jenkins pipeline

Creating a Jenkins pipeline and making it execute when a push is made to either Gitlab or Gitea requires a bit more configuration, which is expected. The way it works is that Gitlab and Gitea will notify Jenkins to execute the pipeline through a webhook.

I will create two pipelines, one for when Gitea calls a webhook and another for when Gitlab calls a webhook. I could make just one pipeline and make it aware of which git server is calling it with some parameter, but because I want to keep all pipelines or workflows as similar as possible, I cannot have a parameter or different configurations for Jenkins.

Both pipelines will be similar to each other, the only difference is the git server it fetches from and pushes to, and the webhook URL that triggers it. Both Jenkinsfile can be checked on my homelab repository, [Gitea's Jenkinsfile](https://github.com/Joao-Andrade/homelab-devops/blob/v9/scripts/management-node/testing-apps/ci/test_repo/Jenkinsfile.gitea_openbao_harbor) and [Gitlab's Jenkinsfile](https://github.com/Joao-Andrade/homelab-devops/blob/v9/scripts/management-node/testing-apps/ci/test_repo/Jenkinsfile.gitlab_openbao_harbor).

To create the pipeline, on Jenkins, I did a similar approach as I did when [Creating a simple pipeline on Jenkins](#creating-a-simple-pipeline-on-jenkins), but this time I used the content of the Jenkinsfiles mentioned above. I also added the Trigger option to trigger builds remotely.

![Pipeline triggers](./images/9-ci-34.png)

When created both pipelines, they should appear on the Jenkins main page.

![Jenkins main page](./images/9-ci-35.png)

Now in order to be executed when there is a push on either Gitlab or Gitea repository, it is necessary to define a webhook on each git server to point to the Jenkins pipeline trigger URL.

Note that on the pre-requisites section, I already prepared both [Git servers to allow the webhook to reach Jenkins through the internal URL](#adding-jenkins-kubernetes-service-url-to-gitlab-and-gitea-allowed-urls-for-webhooks) and on the integrations section I also created the [Jenkins api tokens](#configuring-jenkins-api-tokens-for-gitea-and-gitlab-webhooks) to be used by the webhooks.

For the tokens, both Gitlab and Gitea require them to be encoded in Base64 with the username. For example, on MacOS to do this I did the following command:

```sh
printf 'admin:11ebthetokence5b' | base64
```

#### Gitea webhook

To add a webhook to Gitea's repository, on the repository settings, clicked on the `Webhooks` on the left side menu and clicked on `Add Webhook` and selected the `Gitea` option.

For the configuration of the webhook, I defined the `target URL` as `http://jenkins.jenkins.svc.cluster.local:8080/job/gitea_exammple_pipeline/build`, gave a `webhook name` for the pipeline (I gave the name `jenkins-pipeline`), added an `Authorization Header` with the content `Basic <user:token as base64>` (Check previous sub section for the command to convert to base64), and selected the `Trigger On` to be on `Push Events`.

![Gitea webhook](./images/9-ci-36.png)

Now when a push is done to the repository, the Jenkins pipeline should start.

![Gitea webhook execution on Jenkins](./images/9-ci-37.png)

I can check the logs and status of the job by clicking on it and on Gitea registry and Harbor, I can see the images there.

![Gitea push image to Gitea registry](./images/9-ci-38.png)

![Gitea push image to Harbor registry](./images/9-ci-39.png)

#### Gitlab webhook

To add a webhook to Gitlab's repository, on the repository side menu, clicked on `Settings`->`Webhooks`. On the page, clicked the `Add new webhook` button.

For the configuration of the webhook, I defined the `Name` (I gave the name `jenkins-pipeline`) and `Description`, the `URL` as `http://jenkins.jenkins.svc.cluster.local:8080/job/gitlab_example_pipeline/build` and `Trigger` on `push events` for all branches. I also added a `Custom Header` with the `Header name` as `Authorization` and the `Header value` as `Basic <user:token as base64>` (Check previous sub section for the command to convert to base64). Then disabled the `SSL verification` and clicked on `Add webhook`.

![Gitlab webhook](./images/9-ci-40.png)

![Gitlab webhook second image](./images/9-ci-41.png)

Now when a push is done to the repository, the Jenkins pipeline should start.

![Gitlab webhook execution on Jenkins](./images/9-ci-42.png)

I can check the logs and status of the job by clicking on it and on Gitlab registry and Harbor, I can see the images there.

![Gitlab push image to Gitlab registry](./images/9-ci-43.png)

![Gitlab push image to Harbor registry](./images/9-ci-44.png)

## Conclusion

Overall I think all of the CI tools are very capable for what I intend to do. The advantage of choosing the Git CI tool over Jenkins is that it integrates nicely with the git server and does not need to have extra configurations or users or tokens to make it work with the repositories. On the other hand, Jenkins allows to separate the CI tool from the git server, which means if I decide afterwards to use another git server or another application, I can do so without impacting the CI tool.

Regarding integrating each CI tool with the other services:

 - I found that Gitlab Runners are the easiest one to configure as everything related to Gitlab works outside the box, and even for Harbor and OpenBao, setting up the tokens and using them is straightforward.
 - Gitea Actions runner on the other hand, doesn't work straight out of the box with Gitea registry and needed to set up a Gitea token with the permissions to do so.
 - Jenkins requires setting up some tokens on every other tool, including the git servers, which is expected, and it is relatively easy to set up and make the pipelines work as intended.

 As of resource consumption, as I verified on the previous section [about resource consumption of each CI tool](#resource-consumption), the package of Gitlab and Gitlab runner consumes more resources than the other options. If I use Gitlab and Jenkins, it consumes even more and I think it is too heavy for my homelab, so I think I will not use that combination. I will decide on the next article between Gitlab with Gitlab Runner, Gitea with Gitea Runner or Jenkins with Gitea.

 As of personal preference while doing this article:
  
  - Although it is just the initial configuration for Gitea Runner, I don't like that I need to create a token to use the Gitea registry, even if I understand that it creates an additional security layer, which in a company environment it would be actually good.
  - Without any other Jenkins plugins, I feel that checking each step and the logs is much more intuitive on both Gitlab and Gitea. I can visually see all the stages and the logs of just the step that I want, as with Jenkins, I need to read through the logs to see which step the log refers to. I know there are plugins that improves this like the Blue Ocean plugin or the Pipeline Stage View plugin, but I am comparing the tools without any additional plugins that are not required to make it work with the current tools on my homelab.
  - I feel Gitlab runner is the CI tool that I was able to make it work quicker with the least amount of configuration.
  - I liked how each pipeline or workflow is built. All of them have clean steps and rules and are easy to read.

I will not make the final decision in this article, because it depends on the combination of git server, registry and CI tool. That is what the next article is about.

# Cleaning up the CI tools

To clean up the cluster from each CI tool, the procedure is straightforward, but varies between them. Jenkins and Gitea runners are deployed via ArgoCD and Gitlab runner is a parameter on the Gitlab helm chart values. Next I will explain the steps to clean each one of them.

## Cleaning Jenkins

Since it was deployed with ArgoCD, the first step is remove the folder from the repository and wait for ArgoCD to sync. As it is a stateful application, the resources stay on the cluster and need to be removed by hand. From the `management-node`:

```bash
# Check what is left
kubectl --kubeconfig ~/.kube/homelab_cluster01 -n jenkins get all,secrets,pvc,configMaps
kubectl get clusterrole,clusterrolebinding --kubeconfig ~/.kube/homelab_cluster01 | grep -i jenkins

# Remove everything in the namespace, including the Jenkins home (all jobs and history)
kubectl --kubeconfig ~/.kube/homelab_cluster01 delete namespace jenkins
```

## Cleaning Gitea Actions runner

Like Jenkins, the Gitea Actions runner was deployed via ArgoCD, but it is a stateless application, which means it should be completely removed when removing the folder from the repository. But regardless of that, it is always a good practice to check what is left on the cluster and remove it. From the `management-node`:

```bash
# Check what is left
kubectl --kubeconfig ~/.kube/homelab_cluster01 get all,secrets,pvc,configMaps -n gitea-runner

# Remove everything in the namespace
kubectl --kubeconfig ~/.kube/homelab_cluster01 delete namespace gitea-runner
```

The runner stays registered on Gitea after it is removed from the cluster. To unregister it, on Gitea, go to `Site Administration` -> `Actions` -> `Runners` and delete it.

## Cleaning GitLab Runner

The runner is part of the GitLab Helm chart, so to remove it is only necessary to set on the values file, which is located on `infrastructure/helm-charts/source-control/gitlab/values.yaml` of my [Homelab repository](https://github.com/Joao-Andrade/homelab-devops/tree/v9/infrastructure/helm-charts/source-control/gitlab/values.yaml), the following:

```yaml
gitlab:
  .
  .
  .
  gitlab-runner:
    install: false
```

Then, run the upgrade command from the `management-node`:

```bash
cd infrastructure/helm-charts/source-control/gitlab
helm upgrade gitlab . --kubeconfig ~/.kube/homelab_cluster01 --namespace gitlab

# Confirm there is no runner pod
kubectl --kubeconfig ~/.kube/homelab_cluster01 -n gitlab get pods
```

The runner stays registered on GitLab after its pod is removed. To unregister it, on GitLab, go to `Admin` -> `CI/CD` -> `Runners` and delete it.

## Cleaning Tokens, Robot accounts and other configurations

After removing the CI tools, it is necessary to clean everything I did on the other tools, to make this work, including tokens, robot accounts, webhooks and a few more configurations. To do that, I followed the [Pre requisites section](#pre-requisites) and undid everything I did there.

It is also necessary to clean the webhooks from both Git servers, check [Creating Gitea webhook](#gitea-webhook) and [Creating Gitlab webhook](#gitlab-webhook) sections to know how I created and where.

# Next steps

Now that I tested the CI tools, I have all the components to decide which git server, registry and CI tool to use on my homelab. Check the next article [10 - Git server, registry and CI tool: the decision](./10-Git_registry_ci_tool_the_decision.md).

# Articles

Here's the full list of articles of this series:

 - [1 - Architecture and Hardware](./1-Architecture_and_hardware.md)
 - [2 - Install Proxmox](./2-Install_proxmox.md)
 - [3 - Create and configure LXCs](./3-Create_and_conf_LXCs.md)
 - [4 - Create and configure VMs](./4-Create_and_conf_VMs.md)
 - [5 - Git: Gitlab vs Gitea](./5-Git_gitlab_vs_gitea.md)
 - [6 - Deploy ArgoCD](./6-Deploy_argocd.md)
 - [7 - Secrets: Deploy OpenBao](./7-Secrets_openbao.md)
 - [8 - Registry: Harbor vs git registries](./8-Registry_harbor_vs_git_registries.md)
 - [9 - CI tools: Jenkins vs git runners](./9-CI_tools_jenkins_vs_git_runners.md)
 - [10 - Git server, registry and CI tool: the decision](./10-Git_registry_ci_tool_the_decision.md)
 - [11 - Code quality: Sonar, Trivy, Gitleaks](./11-Code_quality_sonar_trivy_gitleaks.md)
 - [12 - CI/CD](./12-CICD.md)
 - [13 - Observability: Grafana, Prometheus, Loki, Jaeger, SigNoz](./13-Observability_grafana_prometheus_loki_jaeger_sigmoz.md)
 - [14 - Conclusions](./14-Conclusions.md)
