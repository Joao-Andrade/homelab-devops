# Introduction

On this article I will ponder about all the tools I've been using on the past articles, my personal experience with them and decide which tools I will use from now on.

Up to this point, the tools that are not optional are OpenBao and ArgoCD. As of which Git server, Registry tool and CI tool to use, I will make a decision about which I will use on my homelab on this article.

To better visualize the point I am at, from a CI/CD perspective, here is a diagram with the flow and all the tools so far:

![CICD diagram](./images/10-decision-1.png)

## Decision process

I could decide based on the resource consumption, but that is not ideal, as I need to take into account that I want to learn and use multiple tools, if I want to have everything on the same tool or if I should have a tool for each funcionality. This means I need to find a good balance between resource comsumption and what I want to learn from my homelab.

There are three main categories that are going to be decided on this article:

 - Git server:
   - Gitlab vs Gitea
 - Registry:
   - Harbor vs Gitlab Registry vs Gitea Registry
 - CI tool:
   - Jenkins vs Gitlab Runner vs Gitea Runner

Of course both registries and runners associated with each git server are only valid options if I choose the respective git server. So for example if I end up using Gitlab, I will not use either Gitea Registry or Gitea Runner, as those work best with Gitea.

## Why these options for each category

Like I mentioned on the initial article about [the Arquitecture of the homelab](./1-Architecture_and_hardware.md), one of the things I want is to learn and get some experience with different tools. Of course, nothing compares to experience got from working on a real company where I could use the tools daily and maybe make use of a lot more features of each tool than what I end up using and configuring on my homelab. But regardless of that, it is nice to at least be familiar with the tool, how it works and integrates with other tools.

 - Git servers
  - I decided to compare between Gitea and Gitlab because both are popular choices for a homelab. Gitlab is even used by real companies on production environments, so it is always nice to get to know the tool.
 - Registries
  - I decided to compare both Git registries and Harbor, because Harbor is one of the most popular choices when it comes to registry servers and since both Git servers have that functionality, why not try them out.
 - CI tools
  - I decided to compare Jenkins and Gitlab Runner, because Jenkins is an industry standard with a lot of support and plugins, and Gitlab Runner is a good option for a CI tool that is integrated with Gitlab. I also decided to compare with Gitea Runner, because it is a good option for a CI tool that is integrated with Gitea.

# Resource consumption

The first thing I want to clear is resource comsumption. I will try to describe all the possible options and how much resources it consumes from the cluster. The values are based on what I observed on the cluster at the time of this writing with the command `kubectl top pods -A --kubeconfig ~/.kube/homelab_cluster01`, which means these are the values after doing the previous articles.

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

As it is possible to see, any solution with Gitea is clearly better resource wise than any solution with Gitlab, even when Gitea Registry is enabled and with Harbor at same time. One thing I found suprising is that Gitlab Runners consumes way less memory than Gitea Runner. Without surprise is that both Harbor and Jenkins consumes more resources than either registry and CI tool associated with the Git server, because those are complete packages than just a tool that does one specific job as a additional funcionality of the respective git server.

# Decisions

On this section I will describe for each category, what I will choose and why.

## One tool vs many tools

One of the questions I had during this process was, for my homelab, if it would make sense to have everything under one tool, for example Gitlab with Gitlab registry and gitlab runner, or if it makes more sense to have each tool do it's specific job, for example Gitea with Harbor and Jenkins. This means that I could either manage and configure everything on one git server or I had to manage multiple tools, which meant to probably manage three different configurations, like management all the users and tokens on different places instead of one. Of course on a real company the decision may be way more complex than this and maybe they have some kind of SSO (single sign on), so that may not even be a factor.

Personally, I don't mind either way but if Gitlab was not consuming too many memory, I would probably choose Gitlab with it's registry and runner and I liked a lot the experience I had with it.

## Git server

## Registry

## CI tool

# The choosen stack

![Choice CICD diagram](images/10-decision-2.png)

# Cleaning up

# Conclusion

After evaluating the tools I've tried, I've decided that the best was to have a different tool for each functionality. Of course I could go with everything Gitea and save on the resource consumption, but I feel I would miss out on the experience of using both Jenkins and Harbor.

As of registry, personally I would not choose Gitea registry, as I find that registering each package to the respective repository is a bit annoying for my use case. So the decision would fall under Gitlab's registry or Harbor.

I decided to not go with Gitlab as it consumes way too much resources, and on my homelab, with limited CPU and specially RAM, I could not use it, when Gitea uses a fraction of the resources. So that ended up deciding the registry question as well.

Gitea Actions is really good, with the possibility of having different workflows for the same repository, unlike Gitlab, which allows only for one file. So the decision there was between Gitea Runner and Jenkins, which I ended up choosing Jenkins as it is an industry standard with a lot of support and plugins, and I want to learn more about Jenkins.

The tool I've decided to use are:

- Git server: Gitea
- CI tool: Jenkins
- Registry: Harbor

Of course this is my personal choice based on my needs and resources, and maybe anyone reading this may have a different opinion.

# Next steps

Now that I decided on which git server, registry server and CI tool to use, I can continue to implement more tools for my homelab CICD pipeline. Next I will try to implement some code quality reviews and security scans to CICD. Check the next article [11 - Code quality: Sonar, Trivy, Semgrep](./11-Code_quality_sonar_trivy_semgrep.md).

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