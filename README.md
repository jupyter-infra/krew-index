# jupyter-infra krew index

The [krew](https://krew.sigs.k8s.io/) index of the kubectl plugins that
[jupyter-infra](https://github.com/jupyter-infra) publishes. krew is kubectl's plugin
manager, and an index is the list of plugins it installs from.

## Install a plugin

With krew [installed](https://krew.sigs.k8s.io/docs/user-guide/setup/install/), add the
index once, then install from it:

```
kubectl krew index add jupyter-infra https://github.com/jupyter-infra/krew-index.git
kubectl krew install jupyter-infra/workspace
```

| To | Run |
|----|-----|
| Upgrade to later releases | `kubectl krew upgrade` |
| Remove the plugin | `kubectl krew uninstall workspace` |
| Remove the index, once its plugins are removed | `kubectl krew index remove jupyter-infra` |

## Plugins

| Plugin | Command | What it does | Source |
|--------|---------|--------------|--------|
| `workspace` | `kubectl workspace` | SSH and VS Code access to [jupyter-k8s](https://github.com/jupyter-infra/jupyter-k8s) workspaces | [kubectl-workspace](https://github.com/jupyter-infra/kubectl-workspace) |

Report a problem with a plugin in its source repository.

## How the index is updated

The manifests under `plugins/` are written by the release workflow of each plugin's
repository, one commit per release, so a plugin appears here with its first release. A
check then installs the plugin for every platform from the release that the manifest
names. [AGENT.md](AGENT.md) has the layout, the checks and how to move the index back to
an earlier release.
