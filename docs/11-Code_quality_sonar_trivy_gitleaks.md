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

Gitleaks does not need a server, as it can be a CLI command from the CI tool. To use Gitelaks from Jenkins, I changed the [Jenkinsfile example file I have on my homelab repository](https://github.com/Joao-Andrade/homelab-devops/blob/v11/scripts/management-node/testing-apps/ci/test_repo/Jenkinsfile) to include a pod that runs gitleaks against the repository code and then add a step to do that.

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



# Cleaning up

# Conclusion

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
 - [11 - Code quality: Sonar, Trivy, Semgrep](./11-Code_quality_sonar_trivy_semgrep.md)
 - [12 - CI/CD](./12-CICD.md)
 - [13 - Observability: Grafana, Prometheus, Loki, Jaeger, SigNoz](./13-Observability_grafana_prometheus_loki_jaeger_sigmoz.md)
 - [14 - Conclusions](./14-Conclusions.md)