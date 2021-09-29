## Troubleshooting Flux

:round_pushpin: By defeault `kubectl` and `flux` will look at your `~/.kube/config` file for server and authentication information for querying the Kubernetes API. You can change this behavior by running `export KUBECONFIG=./kubeconfig` for your current shell session.

Flux has a wide range of CLI options available be sure to run `flux --help` to view more!

### Manually sync Flux with your Git repository

```sh
flux reconcile source git flux-system
```

### Show the status of your `kustomization`s

```sh
flux get kustomizations -A
```

### Show the status of your `gitrepository`s

```sh
flux get sources git -A
```

### Show the status of all your `helmrreleases`s

```sh
flux get helmrelease -A
```

### Show the status of a single `helmrreleases`

:round_pushpin: Notice the `Status` field

```sh
kubectl describe helmrelease metallb -n kube-system
```

### Show the status of all your `helmrepository`s

```sh
flux get sources helm -A
```
