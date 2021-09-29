## Integrating Renovatebot

[Renovatebot](https://www.whitesourcesoftware.com/free-developer-tools/renovate/) will scan your repository and offer PRs when it finds dependencies out of date. Common dependencies it will discover and update are Ansible Galaxy Roles, Terraform Providers, Kubernetes Helm Charts, Kubernetes Container Images, Pre-commit hooks, and more!

### Configuring Renovatebot

Click the 'Configure' button over at their [Github app page](https://github.com/apps/renovate) and choose your repository.

The base Renovate configuration provided in your repository can be view at [.github/renovate.json5](https://github.com/k8s-at-home/template-cluster-k3s/blob/main/.github/renovate.json5)

### Updating Helm charts

By default Renovatebot does not work with Flux out of the box. We have included a [Github Workflow](https://github.com/k8s-at-home/template-cluster-k3s/blob/main/.github/workflows/renovate-schedule.yaml) which uses a custom [Github Action](https://github.com/k8s-at-home/renovate-helm-releases) created by the community. This will be a work-around until it's officially supported by Renovate.
