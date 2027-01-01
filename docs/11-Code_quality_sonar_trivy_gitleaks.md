# Introduction

Now that I finally choose a git server, a registry and a CI tool, I can move to the next step, which is implementing some scanner tools to analize the code or built images for security, bugs or vulnerabilities. On this article, I will try to implement Sonarqube for code quality, Trivy to scan the images built for vulnerabilities and Gitleaks for secrets exposed in the repositories.

# Why scan and what advantages it brings

Scanning regularly the code for bugs or other issues helps to identify potential problems before releasing, so I can fix or mitigate them before creating the image and pushing it to the cluster. Scanning for known vulnerabilities is also very important, because I may use an image from a public registry as a base for my images, that may be compromised and have a serious vulnerability that hackers may exploit, and so I can update the images on my cluster to ensure I have images that, at the time of the scan, should be safer that the previous versions.

 - Gitleaks
  - It scans the repositories for secrets exposed
- Sonarqube
  - Is a code quality scanner which can identify bugs and code smells in the code
 - Trivy
  - It is a vulnerability scanner for images built and the dependencies that the code on a repository use
 
# Deploying the scanners

## Gitleaks

Gitleaks does not need a server, as it can be a CLI command from the CI pipeline. To use Gitelaks from Jenkins, I changed the [Jenkinsfile example file I have on my homelab repository](https://github.com/Joao-Andrade/homelab-devops/blob/v11/scripts/management-node/testing-apps/ci/test_repo/Jenkinsfile) to include a pod that runs gitleaks against the repository code and then add a step to do that.

```yaml
pipeline {
    agent {
        kubernetes {
            yaml '''
            ....
            spec:
              ....
              containers:
                - name: gitleaks
                  image: zricethezav/gitleaks:v8.30.1
                  command:
                    - sleep
                  args:
                    - "9999999"
            '''
        }
    }
    ....
    stage('Scan for secrets (Gitleaks)') {
      steps {
        container('gitleaks') {
          // Scans the files and the git history of src/. --redact hides the
          // secret values in the log. A finding fails the build (exit code 1).
          sh '''
            git config --global --add safe.directory "$WORKSPACE/src"
            gitleaks git --redact --verbose "$WORKSPACE/src"
          '''
        }
      }
    }
}
```

When the pipeline runs, it will detect any secrets exposed on the repository.

For example I added a variable to the [python example file of my homelab repository](https://github.com/Joao-Andrade/homelab-devops/blob/v11/scripts/management-node/testing-apps/ci/test_repo/app.py) 
secret_app_key="withRandomValues" and the pipeline detects it.

![Gitleaks detection](./images/11-vulnerabilities-1.png)

## Trivy

Trivy can be installed as an standalone pod on the cluster, but because it is already included with Harbor, I decided to use it with Harbor, so when an image is pushed to Harbor, it will be scanned for vulnerabilities.

To enable Trivy on Harbor, on Harbor UI, I needed to go to the configuration page of the Harbor projecr and enable the scanner for evey push to project of the registry.

![Trivy configuration](./images/11-vulnerabilities-2.png)

Then when I build an image I want to push it to Harbor, so it can be scanned.

![Trivy scan](./images/11-vulnerabilities-3.png)

## Sonarqube

### Sonarqube Helm Chart

The Sonarqube project has an [official helm chart](https://sonarsource.github.io/helm-chart-sonarqube/). My chart on my [homelab repository](https://github.com/Joao-Andrade/homelab-devops/tree/v11/infrastructure/helm-charts/argo-deploys/stateful/ci/sonarqube) is based on that and then I override some values. The official chart no longer bundles PostgreSQL, so this chart also adds a small single-instance PostgreSQL.

### Deploying Sonarqube on the kubernetes cluster

Sonarqube requires two secrets to be created.
- A postgresql password for Sonarqube
- A sonarqube password for monitoring. This is for the liveness probes to check whether the Sonarqube pods are healthy.

To do that, from the `management-node`, I did the following commands:

```bash
kubectl create namespace sonarqube --kubeconfig ~/.kube/homelab_cluster01

# Password of the database user
kubectl create secret generic sonarqube-db -n sonarqube --kubeconfig ~/.kube/homelab_cluster01 \
  --from-literal=password=<db-password>

# Passcode for the health probes of SonarQube
kubectl create secret generic sonarqube-monitoring -n sonarqube --kubeconfig ~/.kube/homelab_cluster01 \
  --from-literal=passcode=<monitoring-passcode>
```

Then copied the [Sonarqube folder with the helm chart](https://github.com/Joao-Andrade/homelab-devops/tree/v11/infrastructure/helm-charts/argo-deploys/stateful/ci/sonarqube) to the Gitea repository that ArgoCD is watching under the stateful folder, `infrastructure/helm-charts/argo-deploys/stateful/ci/sonarqube`. ArgoCD will notice the folder and deploy it on the cluster.

Once deployed, confirm the pods are running on the cluster:

```bash
kubectl --kubeconfig ~/.kube/homelab_cluster01 get pods -n sonarqube
```

### Update Reverse Proxy

Like on the previous articles, I need to update the reverse proxy configuration to access the Sonarqube web UI. The config is on [infrastructure/ansible/playbooks/update-reverse-proxy-config.yaml of my homelab](https://github.com/Joao-Andrade/homelab-devops/blob/v11/infrastructure/ansible/playbooks/update-reverse-proxy-config.yaml) and the new url will be:

 - http://sonarqube.internal

To apply the change to the reverse proxy, I executed the following command from the `management-node`, with the repository cloned:

```bash
# cd into infrastructure/ansible/playbooks
ansible-playbook update-reverse-proxy-config.yaml
```

### Accessing Sonarqube web UI

On the browser, accessed Sonarqube through the URL `http://sonarqube.internal`. For the first login, the user and password are `admin` and `admin`, but after the first login, it asks to change the password.

When set the new password, Sonarqube is accessible.

![Sonarqube page](./images/11-vulnerabilities-4.png)

### Configure Sonarqube token for Jenkins pipeline

In order to Jenkins to be able to create Sonarqube projects and send the analisis there, it needs a token.

To create a token on Sonarqube, on the Sonarqube UI, I accessed the User settings and clicked on the `Security` on the side menu. Then Generated a token to use on Jenkins.

![Sonarqube token](./images/11-vulnerabilities-5.png)

After creating the token, I added it to OpenBao so it can be used by Jenkins. I created a secret under `homelab-secrets/jenkins/sonarqube-token` with a key `token` and the value is the token generated on Sonarqube.

![Openbao secret](./images/11-vulnerabilities-6.png)

### Using on the Jenkins pipeline

To update the Jenkins pipeline so it uses Sonarqube to scan the code, I did the following changes. Check the [Jenkins example pipeline on my homelab repository](https://github.com/Joao-Andrade/homelab-devops/blob/v11/scripts/management-node/testing-apps/ci/test-repo/Jenkinsfile):

```yaml
pipeline {
    agent {
        kubernetes {
            yaml '''
            ....
            spec:
              ....
              containers:
                - name: sonar-scanner
                  image: sonarsource/sonar-scanner-cli:12.5.0.4351_8.5.0
                  command:
                    - sleep
                  args:
                    - "9999999"
              '''
        }
    }
    ....
    environment {
      ....
      SONAR_HOST_URL    = 'http://sonarqube-sonarqube.sonarqube.svc.cluster.local:9000'
      SONAR_PROJECT_KEY = 'pipeline-example'
    }
    ....
    stage('SonarQube analysis') {
      steps {
        script {
          def configuration = vaultConfiguration()
          def secrets = [
            [path: 'homelab-secrets/Sonarqube/Jenkins-token', engineVersion: 2, secretValues: [
            [envVar: 'SONAR_TOKEN', vaultKey: 'token']]]
            ]
            withVault([configuration: configuration, vaultSecrets: secrets]) {
              container('sonar-scanner') {
                sh '''
                  cd "$WORKSPACE/src"
                  sonar-scanner \
                    -Dsonar.projectKey="$SONAR_PROJECT_KEY" \
                    -Dsonar.sources=. \
                    -Dsonar.working.directory=/tmp/.scannerwork \
                    -Dsonar.qualitygate.wait=true
                  '''
              }
            }
          }
        }
      }
}
```

After updating the Jenkins pipeline, I tried to run it and here's the result on both Jenkins and Sonarqube.

Jenkins log:

![Jenkins pipeline result](./images/11-vulnerabilities-7.png)

Sonarqube page:

![Sonarqube result](./images/11-vulnerabilities-8.png)

On Sonarqube, I can check the details of the scan and what issues it gets.

![Sonarqube result details](./images/11-vulnerabilities-9.png)

# Cleaning up

## Gitleaks

To cleanup gitleaks, there is no need to do anything on the cluster, since it is a CLI command, it is good to just removing the step from the pipeline.

## Trivy

Trivy is also available on Harbor, so to disable the scans on the images, I just need to disable the scan on Harbor UI. On Harbor UI, I needed to do something similar to what I did on the previous section [about enabling Trivy on Harbor](#trivy), which is to go to the configuration page of the Harbor projecr and disable the scanner for evey push to project of the registry.


## Sonarqube

Sonarqube was deployed through ArgoCD, so to remove it, I need to remove the Sonarqube folder from the Gitea repository that ArgoCD is watching and wait for ArgoCD to remove the Sonarqube application. Then, from the `management-node`, confirm and remove any resource still on the cluster.

```bash
# Check what is left
kubectl --kubeconfig ~/.kube/homelab_cluster01 -n sonarqube get all,secrets,pvc,configMaps

# Remove everything in the namespace, including the volumes (analysis history and database)
kubectl --kubeconfig ~/.kube/homelab_cluster01 delete namespace sonarqube
```

# Conclusion

On this article I successfully implemented some tools that are able to scan the repositories, images and code for vulnerabilities.

 - Gitleaks for secrets exposed on a repository.
 - Trivy on Harbor for vulnerabilities in images.
 - Sonarqube for code quality and vulnerabilities.

All of these tools can be used on a CI pipeline, which means I was able to change a Jenkins pipeline to include steps that would use these tools for the scans.

# Next steps

Now that I can analize the code and images for vulnerabilities and bugs, I can move to the next step, which is completing my CICD pipeline so I can fully automate the deployment of applications. Check the next article [12 - CI/CD](./12-CICD.md).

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