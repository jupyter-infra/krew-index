# krew-index Developer Guide

> Note: `CLAUDE.md` is a symlink to this file (`AGENT.md`).
> Always edit `AGENT.md` directly, never `CLAUDE.md`.

## Project Overview

The [krew](https://krew.sigs.k8s.io/) index of jupyter-infra's kubectl plugins. Users add
it with `kubectl krew index add`, and krew installs a plugin from the manifest it finds
here. The repository holds no code. krew clones it, so its layout is krew's:

```
plugins/<plugin>.yaml    one manifest per plugin, named after the plugin
```

## Invariants

- A manifest is generated, not edited. GoReleaser writes it in the release workflow of
  the plugin's repository, and that workflow pushes it here with a deploy key, one commit
  per release, named `<plugin> <version>`. For `workspace` that is the `krew-index` job
  of `release.yml` in [kubectl-workspace](https://github.com/jupyter-infra/kubectl-workspace).
- Write access here decides what users install. krew checks a downloaded archive against
  the `sha256` in the manifest and nothing else. The ruleset on `main` therefore takes a
  direct push from deploy keys and the maintainers only, and sends every other change
  through a reviewed pull request.
- The index moves forward. A release workflow leaves the index as it is when the index
  holds a later version of its plugin, and pre-releases are not pushed.
- `main` keeps its name. A krew client follows the branch it cloned, so after a rename
  the clients that already added the index would stop seeing new releases.

## Checks

`.github/workflows/validate.yml` runs on every push to `main` and on every pull request:

- `validate-krew-manifest`, krew's own validator, checks each manifest and installs the
  plugin for every platform from the address the manifest names. A manifest whose
  release is missing, or whose checksum does not match the archive, fails here.
- krew then installs each plugin from this checkout the way a user does, through
  `kubectl krew index add`, and the plugin's `--help` runs.

A failed run on `main` after a release means that users cannot install that release.

## Moving the index back

Revert the commit of the bad release with `git revert` in a pull request. New installs
and upgrades then take the earlier release. krew does not move a user who already has
the bad release back, so those users get the fix with the next release.

## Setup

What the files in this repository do not show:

- A deploy key with write access. Its private half is the secret `KREW_INDEX_DEPLOY_KEY`
  of the `krew-index` environment in kubectl-workspace. Add a key on the settings page:
  one added with `gh repo deploy-key add` disappears when the CLI's authorization is
  revoked.
- The ruleset on `main`: no deletion, no force push, and a pull request with one approval
  and a passing `Validate the manifests` check, with deploy keys and the maintainers on
  its bypass list.

A second plugin brings its own manifest from its own release workflow and gets a row in
the README's table.
