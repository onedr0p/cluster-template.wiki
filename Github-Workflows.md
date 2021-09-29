## Integrating GIthub Workflows

### Updating Flux

- [Flux upgrade schedule](https://github.com/k8s-at-home/template-cluster-k3s/blob/main/.github/workflows/flux-schedule.yaml) - workflow to upgrade Flux.

### Finding new version of Helm charts

- [Renovate schedule](https://github.com/k8s-at-home/template-cluster-k3s/blob/main/.github/workflows/renovate-schedule.yaml) - workflow to annotate `HelmRelease`'s which allows [Renovate](https://www.whitesourcesoftware.com/free-developer-tools/renovate) to track Helm chart versions.
