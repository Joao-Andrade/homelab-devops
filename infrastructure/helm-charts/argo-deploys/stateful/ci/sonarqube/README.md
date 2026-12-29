# sonarqube

This chart uses as a base the [official SonarQube Helm chart](https://github.com/SonarSource/helm-chart-sonarqube) (chart `2026.6.1001`, SonarQube Community Build `26.12.0.136340`). The official chart no longer bundles PostgreSQL, so this chart adds a small single-instance one (`templates/postgres.yaml`). SonarQube and its database run only on the worker nodes (never on the control plane, which has little free memory).

All the toggles live in [`values.yaml`](./values.yaml).

## Resources

The official chart defaults to 4096M of memory requested and 10240M as limit, which is too much for my homelab. In [`values.yaml`](./values.yaml) the JVM heaps are reduced (web, compute engine and search, 512 MB each) and the container gets 5120Mi, both as request and limit. These values are an estimate, not measured: if the pod is `OOMKilled` or does not start, increase them. The PostgreSQL has 256Mi requested and 512Mi as limit.

Check the real consumption with:

```bash
kubectl --kubeconfig ~/.kube/homelab_cluster01 top pods -n sonarqube
```

## Secrets

No passwords are stored in git. Before deploying, create the namespace and two Secrets by hand, replacing the placeholders:

```bash
kubectl create namespace sonarqube --kubeconfig ~/.kube/homelab_cluster01

# Password of the database user
kubectl create secret generic sonarqube-db -n sonarqube --kubeconfig ~/.kube/homelab_cluster01 \
  --from-literal=password=<db-password>

# Passcode for the health probes of SonarQube
kubectl create secret generic sonarqube-monitoring -n sonarqube --kubeconfig ~/.kube/homelab_cluster01 \
  --from-literal=passcode=<monitoring-passcode>
```

## Node requirements

SonarQube embeds Elasticsearch, which needs `vm.max_map_count` of at least `524288` on the node. By default the chart sets it with a **privileged init container** (`initSysctl.enabled: true`) that changes the setting on the worker where the pod runs. To avoid that, set it yourself on the worker VMs and set `initSysctl.enabled: false`:

```bash
sudo sysctl -w vm.max_map_count=524288
echo "vm.max_map_count=524288" | sudo tee /etc/sysctl.d/99-sonarqube.conf
```

# Deploy

## Via ArgoCD Application Set

This chart is under the [`infrastructure/helm-charts/argo-deploys/stateful/`](../../) folder, so the `argo-deploys-stateful` ApplicationSet deploys it into the `sonarqube` namespace (the namespace is the name of this folder). It is stateful because the analysis history and the database must be kept on persistent volumes. Create the Secrets above first.

## Manually deploying the helm-chart

From the management node, with the repository cloned:

```bash
cd infrastructure/helm-charts/argo-deploys/stateful/ci/sonarqube
helm repo add sonarqube https://SonarSource.github.io/helm-chart-sonarqube
helm dependency update
helm install sonarqube . --kubeconfig ~/.kube/homelab_cluster01 --namespace sonarqube
```

# Using it

The hostname needs to be on the reverse proxy configuration (`sonarqube.internal` was added to the template, so run the `update-reverse-proxy-config.yaml` playbook) and on the `/etc/hosts` of the computer, pointing to the reverse proxy.

Login on `http://sonarqube.internal`. The default login is `admin` / `admin`, and SonarQube asks to change the password on the first login. The first start takes a few minutes.

# Cleaning up

If it was deployed via ArgoCD, remove the folder from the repository and wait for ArgoCD to sync. Because it is stateful, the resources stay on the cluster and need to be removed by hand:

```bash
# Check what is left
kubectl --kubeconfig ~/.kube/homelab_cluster01 -n sonarqube get all,secrets,pvc,configMaps

# Remove everything in the namespace, including the volumes (analysis history and database)
kubectl --kubeconfig ~/.kube/homelab_cluster01 delete namespace sonarqube
```

If it was installed manually, run `helm uninstall sonarqube --kubeconfig ~/.kube/homelab_cluster01 --namespace sonarqube --wait` first and then check the same resources.
