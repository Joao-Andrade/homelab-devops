# Introduction

In this article I will ponder about all the tools I've been using on the past articles, my personal experience with them and decide which tools I will use from now on.

Up to this point, the tools that are not optional are OpenBao and ArgoCD. As for which Git server, Registry tool and CI tool to use, I will make that decision in this article.

To better visualize the point I am at, from a CI/CD perspective, here is a diagram with the flow and all the tools so far:

![CICD diagram](./images/10-decision-1.png)

As it can be seen from the above image:
 - Git server:
   - I can commit to two repositories, Gitea and Gitlab.
 - Starting a pipeline:
   - All pipelines fetch credentials from OpenBao.
   - When a push is made to Gitlab, there is a Gitlab pipeline that is run on a Gitlab Runner and there is a webhook that triggers the Jenkins Pipeline.
   - When a Push is made to Gitea, a Gitea pipeline is triggered on a Gitea Runner and there is also a webhook that starts the Jenkins pipeline.
 - Pushing image to registry:
   - After the image is built on Gitlab Runner, it is pushed to Gitlab Registry and Harbor.
   - After the image is built by Gitea Runner, it is pushed to Gitea registry and Harbor.
   - After the image is built on Jenkins, it is pushed to Harbor and Gitlab Registry or Gitea registry, depending on the pipeline.

## Decision process

I could decide based on the resource consumption, but that is not ideal, as I need to take into account that I want to learn and use multiple tools, if I want to have everything on the same tool or if I should have a tool for each functionality. This means I need to find a good balance between resource consumption and what I want to learn from my homelab.

There are three main categories that are going to be decided on this article:

 - Git server:
   - Gitlab vs Gitea
 - Registry:
   - Harbor vs Gitlab Registry vs Gitea Registry
 - CI tool:
   - Jenkins vs Gitlab Runner vs Gitea Runner

Of course both registries and runners associated with each git server are only valid options if I choose the respective git server. So for example if I end up using Gitlab, I will not use either Gitea Registry or Gitea Runner, as those work best with Gitea.

## Why these options for each category

Like I mentioned on the initial article about [the Architecture of the homelab](./1-Architecture_and_hardware.md), one of the things I want is to learn and get some experience with different tools. Of course, nothing compares to experience got from working on a real company where I could use the tools daily and maybe make use of a lot more features of each tool than what I end up using and configuring on my homelab. But regardless of that, it is nice to at least be familiar with the tool, how it works and integrates with other tools.

 - Git servers
   - I decided to compare between Gitea and Gitlab because both are popular choices for a homelab. Gitlab is even used by real companies on production environments, so it is always nice to get to know the tool.
 - Registries
   - I decided to compare both Git registries and Harbor, because Harbor is one of the most popular choices when it comes to registry servers and since both Git servers have that functionality, why not try them out.
 - CI tools
   - I decided to compare Jenkins and Gitlab Runner, because Jenkins is an industry standard with a lot of support and plugins, and Gitlab Runner is a good option for a CI tool that is integrated with Gitlab. I also decided to compare with Gitea Runner, because it is a good option for a CI tool that is integrated with Gitea.

# Resource consumption

The first thing I want to clear is resource consumption. I will try to describe all the possible options and how much resources it consumes from the cluster. The values are based on what I observed on the cluster at the time of this writing with the command `kubectl top pods -A --kubeconfig ~/.kube/homelab_cluster01`, which means these are the values after doing the previous articles.

```bash
gitea        gitea-xxxx-xxxx                       7m   130Mi
gitea-runner gitea-runner-runner-0                 2m   405Mi
gitlab       gitlab-gitaly-0                       3m   432Mi
gitlab       gitlab-gitlab-runner-xxxx-xxxx        1m   85Mi
gitlab       gitlab-gitlab-shell-xxxx-xxxx         8m   19Mi
gitlab       gitlab-minio-xxxx-xxxx                1m   29Mi
gitlab       gitlab-postgresql-0                   7m   275Mi
gitlab       gitlab-redis-master-0                 14m  63Mi
gitlab       gitlab-registry-xxxx-xxxx             1m   76Mi
gitlab       gitlab-registry-xxxx-xxxx             1m   31Mi
gitlab       gitlab-sidekiq-all-in-1-v2-xxxx-xxxx  50m  1657Mi
gitlab       gitlab-toolbox-xxxx-xxxx              1m   1Mi
gitlab       gitlab-webservice-default-xxxx-xxxx   9m   2409Mi
harbor       harbor-core-xxxx-xxxx                 1m   122Mi
harbor       harbor-database-0                     6m   81Mi
harbor       harbor-jobservice-xxxx-xxxx           2m   20Mi
harbor       harbor-portal-xxxx-xxxx               1m   8Mi
harbor       harbor-redis-0                        3m   14Mi
harbor       harbor-registry-xxxx-xxxx             1m   79Mi
harbor       harbor-trivy-0                        1m   142Mi
jenkins      jenkins-0                             2m   851Mi
```

Note that Gitea registry is enabled by default, but unless it is doing something, like pushing or pulling an image, it consumes very little resources. I will not discriminate Gitea and Gitea Registry on the next table but there is an option on the Gitea values file of the Helm Chart to disable the `packages` functionality. If I decide to not use it, but use Gitea, I will explain how to do so.

| Stack | CPU | RAM |
|-------|-----|-----|
| Harbor | 15m | 466Mi |
| Jenkins | 2m | 851Mi |
| Gitlab | 93m | 4885Mi |
| Gitlab Runner | 1m | 85Mi |
| Gitlab Registry | 2m | 107Mi |
| Gitlab + Gitlab Runner | 94m | 4970Mi |
| Gitlab + Gitlab Registry | 95m | 4992Mi |
| Gitlab + Gitlab Registry + Gitlab Runner | 96m | 5077Mi |
| Gitlab + Harbor + Gitlab Runner | 109m | 5436Mi |
| Gitlab + Gitlab Registry + Jenkins | 97m | 5843Mi |
| Gitlab + Harbor + Jenkins | 110m | 6202Mi |
| Gitea and Gitea registry | 7m | 130Mi |
| Gitea Runner | 2m | 405Mi |
| Gitea and Gitea Registry + Gitea Runner | 9m | 535Mi |
| Gitea and Gitea Registry + Harbor + Gitea Runner | 24m | 1001Mi |
| Gitea and Gitea Registry + Jenkins | 9m | 981Mi |
| Gitea and Gitea Registry + Harbor + Jenkins | 24m | 1447Mi |

As it is possible to see, any solution with Gitea is clearly better resource wise than any solution with Gitlab, even when Gitea Registry is enabled and with Harbor at same time. One thing I found surprising is that Gitlab Runner consumes way less memory than Gitea Runner. It is not surprising that both Harbor and Jenkins consume more resources than the registry and CI tool associated with the Git server, because they are complete packages, not just a tool that does one specific job as an additional functionality of the git server.

# Decisions

In this section I will describe for each category, what I will choose and why.

## One tool vs many tools

One of the questions I had during this process was, for my homelab, if it would make sense to have everything under one tool, for example Gitlab with Gitlab registry and gitlab runner, or if it makes more sense to have each tool do its specific job, for example Gitea with Harbor and Jenkins. This means that I could either manage and configure everything on one git server or I had to manage multiple tools, which meant to probably manage three different configurations, like managing all the users and tokens on different places instead of one. Of course on a real company the decision may be way more complex than this and maybe they have some kind of SSO (single sign on), so that may not even be a factor.

Personally, I don't mind either way but if Gitlab was not consuming too much memory, I would probably choose Gitlab with its registry and runner because I liked a lot the experience I had with it.

## Git server

Regarding the git servers, the options are Gitea and Gitlab. I feel both serve my needs, although I liked more the experience I had with Gitlab UI. But, there is a problem I cannot ignore, which is the resource consumption. Gitlab consumes way too much memory (almost 5GB) compared to Gitea (130Mi) and for my homelab with limited resources, that is a lot. If the difference were smaller, I would choose Gitlab, but because of that reason, I will go with Gitea for my homelab.

## Registry

For the registry, the options are Harbor, Gitea registry and Gitlab registry. Both git registries are tied to their respective git server, so if I choose Gitea, I cannot use Gitlab registry. Personally I didn't like the experience of using Gitea registry, as I found that registering each package to the respective repository is a manual process, as each package is attached to the user and not to the repository, which is fine and I understand their perspective, but for my use case, I would prefer the images or packages to be attached directly to the respective repository. So the decision would fall under Gitlab's registry or Harbor. But because I chose Gitea as the git server, that leaves only one choice, which is Harbor.

Choosing Harbor comes with some trade offs. This means I will need to manage the registry separately from the git server, which is fine because if Gitea or Harbor becomes unavailable, it should not affect the other one. It also consumes more resources, but it is not as significant as the git servers difference. On the other side, Harbor is a mature project, it is widely used and it will be a good learning opportunity for me.

## CI tool

For the CI tool, the options are Gitea Actions, Gitlab Runner and Jenkins. For the same reason as with the registry, I will not use Gitlab Runner as I will not use Gitlab on my homelab. So the choice is between Gitea Actions and Jenkins. I liked both, and I feel both serve my needs.

I liked a lot Gitea Actions because it allows me to have different workflows for different purposes on one repository. Jenkins is also very good and it is easy to organize the workflows, so it doesn't get confusing if I have multiple repositories with multiple pipelines. One thing Gitea Actions has that is not as good on Jenkins is that on Gitea it shows each step of the workflow separately and I can see the logs of just what I want, where with Jenkins it is all just one long log. But I know this is easily fixed with a plugin, so it is not an issue. It was not an easy choice like for the registry, but because I want to learn different tools, I will go with Jenkins for my homelab.

# The chosen stack

After deciding, for each category, what I will use for my homelab, the choices for the CICD so far are the following:

- Git server: Gitea
- CICD tool: Jenkins
- Registry: Harbor

![Choice CICD diagram](images/10-decision-2.png)

# Cleaning up

Because of the decision about which tools I will use on my homelab, I need to clean up the ones I won't use. But there is an action I need to take care of before cleaning the old tools, which is how ArgoCD currently deploys the applications.

## ArgoCD uses just one git server

As I decided on a previous article [6 - Deploy ArgoCD](./6-Deploy_argocd.md#configure-argocd-application-sets), I set ArgoCD to use two application sets, one for each Git server. Now I need to use only Gitea. To do that, I made sure the stateful folder `infrastructure/helm-charts/argo-deploys/stateful` is also on the Gitea repository, and then I just need to update the ArgoCD application set regarding the stateful applications. Check the [homelab repository](https://github.com/Joao-Andrade/homelab-devops/tree/v10/infrastructure/argo-configs) for the new version of the stateful application set.

Then, from the `management-node`, with the repository cloned, I can just do the following commands:

```bash
cd infrastructure/argo-configs
kubectl apply -f applicationset-stateful.yaml -n argocd --kubeconfig ~/.kube/homelab_cluster01
```

ArgoCD will apply the change and then I accessed ArgoCD, Jenkins, Harbor and OpenBao and confirmed everything is working properly.

## Clean up the unused tools

To clean up Gitlab Runner, Gitlab Registry and Gitlab, it is only necessary to follow the steps I mentioned on my previous article about the Git servers, [Cleaning Gitlab](./5-Git_gitlab_vs_gitea.md#cleaning-gitlab). It is not necessary to clean up Gitlab Registry and Gitlab Runner, because they are a part of the Gitlab Helm chart, so if I do the steps for Gitlab, it also cleans all of them, but if someone else is reading this and wants to use Gitlab with its registry or runner or both, to clean only one of them just follow the steps from my previous articles, [Cleaning Gitlab Runner](./9-CI_tools_jenkins_vs_git_runners.md#cleaning-gitlab-runner) and [Cleaning Gitlab Registry](./8-Registry_harbor_vs_git_registries.md#cleaning-gitlab-registry).

To clean up Gitea Runner, I followed the steps I mentioned on a previous article about the CI tools, [Cleaning Gitea Runner](./9-CI_tools_jenkins_vs_git_runners.md#cleaning-gitea-actions-runner).

To clean up Gitea registry, I needed to add a parameter to Gitea Helm Chart values, which is located on my [homelab repository](https://github.com/Joao-Andrade/homelab-devops/blob/v10/infrastructure/helm-charts/source-control/gitea/values.yaml):

```yaml
gitea:
  gitea:
    config:
      packages:
        ENABLED: false
```

Then from the `management node`, with the repository cloned:

```bash
cd infrastructure/helm-charts/source-control/gitea
kubectl --kubeconfig ~/.kube/homelab_cluster01 scale deployment/gitea --replicas=0 -n gitea
helm upgrade gitea . --kubeconfig ~/.kube/homelab_cluster01 --namespace gitea
kubectl --kubeconfig ~/.kube/homelab_cluster01 scale deployment/gitea --replicas=1 -n gitea
```

After cleaning both Gitea registry and Gitea runner, it is possible to see that the User Settings configuration page on Gitea does not show any option regarding registry or runner.

![Gitea User Settings configuration page](images/10-decision-3.png)

# Adding a Jenkins plugin

One of the complaints I have with the Jenkins I deployed, is that it doesn't show each step of the pipeline separately, but as one long log. To fix this I will add a plugin to Jenkins. There are a lot of options, for example [Pipeline Stage View](https://plugins.jenkins.io/pipeline-stage-view/) or [Open Blue Ocean](https://plugins.jenkins.io/blueocean/), which is no longer actively developed. I will choose the [Pipeline Graph View](https://plugins.jenkins.io/pipeline-graph-view/) because I liked the interface more.

To install it, since Jenkins is deployed through ArgoCD, I just need to update the Jenkins Helm chart values on Gitea repository to include the plugin. Check my previous article about deploying Jenkins [9 - CI tools: Jenkins vs Git runners](./9-CI_tools_jenkins_vs_git_runners.md#deploying-jenkins-on-the-kubernetes-cluster). The values file is located on my [homelab repository](https://github.com/Joao-Andrade/homelab-devops/blob/v10/infrastructure/helm-charts/argo-deploys/stateful/ci/jenkins/values.yaml):

```yaml
jenkins:
  controller:
    additionalPlugins:
      ...
      - "pipeline-graph-view"
```

After updating the values file, ArgoCD will apply the change and I accessed Jenkins, confirmed the plugin is installed and triggered a pipeline.

![Jenkins plugin installed](images/10-decision-4.png)

# Conclusion

After evaluating the tools I've tried, I decided that the best approach was to have a different tool for each functionality. Of course I could go with everything on Gitea and save on resource consumption, but I would miss out on the experience of using both Jenkins and Harbor.

As for the Git server, as I mentioned on the [Git server section](#git-server), Gitlab was ruled out by its resource consumption.

Regarding the registry, as mentioned on the [Registry section](#registry), Gitlab registry was ruled out because I will not use Gitlab as a Git server. I chose Harbor as I liked the experience better than Gitea registry.

About CI tool, as mentioned on the [CI tools section](#ci-tool), I liked all the options but chose Jenkins for learning purposes.

The tools I've decided to use are:

- Git server: Gitea
- CI tool: Jenkins
- Registry: Harbor

Of course this is my personal choice based on my needs and resources, and anyone reading this may have a different opinion.

# Next steps

Now that I decided on which git server, registry server and CI tool to use, I can continue to implement more tools for my homelab CICD pipeline. Next I will try to implement some code quality reviews and security scans to CICD. Check the next article [11 - Code quality: Sonar, Trivy, Gitleaks](./11-Code_quality_sonar_trivy_gitleaks.md).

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