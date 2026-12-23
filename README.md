# launchpad-gitops

What Argo CD runs for [Launchpad](https://github.com/siddant-launchpad/launchpad). A commit here is the only way to change Launchpad's part of the cluster.

- `apps/`: one Argo CD Application per file, picked up by `launchpad-root`
- `platform/`: the manifests those Applications point to

No secrets in plain text: this repo is public.
