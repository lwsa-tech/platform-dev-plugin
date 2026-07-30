---
name: request-trust
description: >-
  Use this skill when a developer needs cluster-scoped resources or a
  privileged Pod Security Standard for their project — operators, CRDs,
  ClusterRoles, host-level access, DinD. By default every project is
  namespace-scoped with PSS `baseline`; trust is granted explicitly by an
  operator adding the project to the env's `trusted_projects` list. This
  skill explains what trust unlocks, how to ask for it, and how it is
  safely revoked.
---

# Request Trust

Trust is the platform's third permission axis — orthogonal to who can
*see* the project (`users.view`) and who can *debug* it (`users.debug`).
It's about what the **project itself** is allowed to deploy.

## Default posture (untrusted)

Every project starts with:

- Namespace label `pod-security.kubernetes.io/enforce: baseline` —
  blocks privileged containers, hostPath / hostNetwork / hostPID / hostIPC,
  and added capabilities beyond the default set. (Unlike `restricted`,
  baseline does allow running as root and writable root filesystems.)
- AppProject `clusterResourceWhitelist: []` — GitOps sync rejects every
  cluster-scoped resource: CRDs, ClusterRoles, ClusterRoleBindings,
  PriorityClasses, ValidatingWebhookConfigurations, all of it. All
  *namespaced* kinds are allowed.

This is enough for the vast majority of workloads, including everything
the blueprint can express.

## What trust unlocks

Adding the project name to the env's `trusted_projects` flips both, for
that project only:

- PSS label becomes `privileged` — privileged pods, hostPath, DinD, etc.
  are admitted.
- `clusterResourceWhitelist` becomes `*/*` — the project's `<env>/helm/`
  chart can template any cluster-scoped resource, e.g. install an
  operator's CRDs.

There's no middle tier: trust is binary and per-project per-env.

## How to ask

Trust is an **operator decision** with no self-service path. The
operator adds your project name to `trusted_projects` in the env's
definition (`envs.tf` in the org's `platform-infra` project) and runs a
terragrunt apply; the change propagates to your namespace label and
AppProject on the next sync.

Include in the request:

1. **The concrete resource that's blocked** — paste the sync error
   (`resource ... is not permitted in project ...`) or the pod admission
   error (`violates PodSecurity "baseline:latest"`). The error names
   exactly what needs trust; sometimes there's an untrusted alternative
   (e.g. a namespaced CR, an unprivileged variant of the image).
2. **Which env(s)** — trust is per-env; ask only where you need it.
3. **Duration** — some needs are one-shot (install a CRD once). Say so;
   trust can be revoked after.

## Verify (after the operator applies)

```bash
kubectl get ns <namespace> -o jsonpath='{.metadata.labels.pod-security\.kubernetes\.io/enforce}'
# expect: privileged
kubectl get appproject <namespace> -n argocd -o jsonpath='{.spec.clusterResourceWhitelist}'
# expect: [{"group":"*","kind":"*"}]
```

Then re-sync the failed app: `argocd app sync argocd/<repo>-chart --grpc-web`.

## Revocation — order matters

Because the platform syncs with `prune: false`, revoking trust in the
wrong order strands resources ArgoCD can no longer touch. The safe
sequence:

1. Remove the cluster-scoped manifests from the repo's `<env>/helm/`.
2. From the project repo, hard-refresh and confirm the pushed cleanup revision,
   then prune **while the project is still trusted**:

   ```bash
   EXPECTED_REVISION="$(git rev-parse HEAD)"
   argocd app get argocd/<repo>-chart --hard-refresh --grpc-web -o json \
     | jq -e --arg revision "$EXPECTED_REVISION" \
         '.status.sync.revisions | index($revision) != null' >/dev/null
   argocd app sync argocd/<repo>-chart --prune --grpc-web
   kubectl get <kind> <removed-name>  # expect: NotFound
   ```

   Do not revoke trust until the resource itself is confirmed absent; the sync
   exit code and `Synced/Healthy` are insufficient.
3. Only then the operator removes the project from `trusted_projects`.

## A realistic example

The demo `forge` project runs a CI runner with Docker-in-Docker — a
`privileged: true` container. Under `baseline` PSS the pod is rejected
at admission; the project needs trust to run it. That's the shape of a
good request: a specific workload, a specific admission error, one env.

## See also

- `helm-chart-author` — what the untrusted `<env>/helm/` chart can do.
- `convention-cheatsheet` §8 — AppProject scoping summary.
