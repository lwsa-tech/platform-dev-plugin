---
name: project-lifecycle
description: >-
  Use this skill when a developer asks to delete a project, rename it,
  transfer it to another org, archive it, or asks "what happens to the
  data when I delete the repo?". The platform's lifecycle model is
  deliberately minimal — create via the landing zone, edit via push,
  delete via an explicit three-step teardown. No rename, no transfer.
  Deleting the SCM repo alone removes NOTHING from the cluster.
---

# Project Lifecycle

- **Create** — landing zone → New Project, or the `create-project`
  skill. Seeds README, `.gitignore`, `<env>/blueprint.yaml`,
  `<env>/helm/`.
- **Update** — edit the blueprint (or `<env>/helm/`), push. ArgoCD syncs
  additions and changes automatically; **removals need the verified prune
  sequence** below.
- **Delete** — three ordered steps, below.
- **No rename, no transfer** — see the end.

## Deleting a project

Background you need to understand first: the platform's ApplicationSets
run in `create-update` mode — they create and update Applications but
**never delete them** (a deliberate data-safety decision; a glitchy SCM
listing must not be able to cascade-delete your databases). So deleting
the SCM repo does **not** tear anything down. Teardown is explicit, and
it's yours to run — it requires being in the project's `users.debug`
list (that role carries the ArgoCD `delete` permission).

A project has up to three Applications: `<repo>-platform` (Namespace +
AppProject), `<repo>-blueprint` (workloads), `<repo>-chart` (the
`<env>/helm/` chart, if any). **Run the steps in this order:**

### 1. Delete the repo in the SCM

```bash
gh repo delete <org>/<repo> --yes          # GitHub
glab repo delete <group>/<repo> --yes      # GitLab
az repos delete --name <repo> --org https://dev.azure.com/<org> --project <team-project>  # AzDO
```

This stops the ApplicationSet from re-discovering the project. If you
delete Applications while the repo still exists, the appset **recreates
them on its next scan** ("flap-back") — and a later cascade delete then
destroys data *and* leaves a fresh empty project behind. Repo first,
always.

### 2. Delete the workload layer — and wait

```bash
argocd login <argocd-host> --sso --grpc-web
argocd app delete <repo>-blueprint <repo>-chart --cascade --grpc-web
```

(Only the apps that exist — `<repo>-chart` may not.) This destroys the
databases and workloads **while their operators are still alive to
drain them** — e.g. removing the finalizers on Percona backup Jobs.
**Wait until the namespace's pods and Jobs are gone** before step 3:

```bash
kubectl get pods,jobs -n <namespace>   # until empty
```

### 3. Delete the platform layer — last

```bash
argocd app delete <repo>-platform --cascade --grpc-web
```

`--cascade` removes the Namespace, AppProject, Secrets and **the PVCs
with your data. There is no undelete.** Back up anything you care about
first (`users.debug` + `kubectl exec`/dump before you start).

Why platform-last: if the Namespace starts terminating while databases
are still being destroyed, a backup Job with a live finalizer wedges the
Namespace in `Terminating` indefinitely — an operator then has to
intervene by hand.

**Multi-env / multi-cluster projects:** repeat steps 2–3 on every
cluster (each has its own ArgoCD: `argocd login` against each host, then
the deletes).

## Verified prune for an update

Run this from the project repo after committing and pushing a removal:

```bash
EXPECTED_REVISION="$(git rev-parse HEAD)"
argocd app get argocd/<repo>-blueprint --hard-refresh --grpc-web -o json \
  | jq -e --arg revision "$EXPECTED_REVISION" \
      '.status.sync.revisions | index($revision) != null' >/dev/null
argocd app sync argocd/<repo>-blueprint --prune --grpc-web
kubectl get <kind> <removed-name> -n <namespace>  # expect: NotFound
```

Use `<repo>-chart` for removals from `<env>/helm/`. The revision check must
succeed before the prune, and the removed resource must be confirmed absent;
the sync exit code or `Synced/Healthy` alone is not proof. Repeat on every
cluster consuming the shared repo.

## No rename, no transfer

The project name **is** the repo name, the Namespace, and the
AppProject; ArgoCD's generator tracks identity by it. Renaming the repo
would orphan everything in flight, and cross-org transfer breaks the
SCM-token / AppProject / registry mapping. The supported path:

1. Create a new project with the new name.
2. Copy `<env>/blueprint.yaml` over; re-seal secrets (sealed values are
   bound to the namespace — see `seal-secret`), migrate data.
3. Tear the old project down (procedure above).

## Parking (the closest thing to "archive")

Empty the blueprint (remove `services`, `dbServers`, etc.), push, then run the
verified-prune sequence above and confirm every workload and PVC is absent.
The Namespace, AppProject and repo remain, and restoring is just a `git revert`.
Note volumes/PVCs declared in the blueprint are pruned with it — data parked
this way is data deleted.

## See also

- `create-project` — creation flow per SCM provider.
- `seal-secret` — why sealed values don't survive a rename.
- `convention-cheatsheet` §11 — lifecycle summary.
