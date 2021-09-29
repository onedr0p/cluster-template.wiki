Welcome to the template-cluster-k3s wiki!

See the **right-hand sidebar for topics**.

## Keep your repository up-to-date with this template

At some point you may want to update your Git repository with some commit from this repository. The following is one method to achieve this.

1. Add this repository as an additional remote

```sh
git remote add tmpl git@github.com:k8s-at-home/template-cluster-k3s.git
```

2. Fetch all the branches

```sh
git fetch tmpl
```

3. List the commits from this repository

```sh
git log tmpl/main
```

4. Pick the commit you want to bring over to your repository

```sh
git cherry-pick ce67a3c
```

5. Push the changes up to your Git remote

```sh
git push origin main
```