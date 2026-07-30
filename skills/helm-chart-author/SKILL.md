---
name: helm-chart-author
description: >-
  Use this skill when a developer asks how to drop raw Kubernetes resources
  into their project alongside the blueprint — CRD instances, Jobs with
  templated args, ConfigMaps with binary data, ServiceMonitors, custom
  Roles, or anything the blueprint schema can't express. The platform
  supports an environment-specific `helm/` chart seeded into every project repo for
  exactly this.
---

# Author the project's helm/ chart

Every project repo carries an optional escape hatch: a plain Helm chart
at `<env>/helm/`. ArgoCD deploys it as a separate Application next to
your blueprint. Reach for it only when the blueprint can't express what
you need — the blueprint stays the primary interface.

## When to use it

- CR instances for operators the platform ships (e.g. a ServiceMonitor,
  a Grafana dashboard ConfigMap, a CNPG `Database`).
- Workload shapes the blueprint doesn't model (sidecars, initContainers,
  StatefulSets, Deployments with exotic securityContext).
- Anything with fine-grained fields the schema hides on purpose.

When the blueprint gains a field for your use case, migrate back — the
blueprint gets network policies, backups, and env-var injection for free;
your raw chart does not.

## How it's wired

- The ApplicationSet creates an Application named **`<repo>-chart`**
  **only if `<env>/helm/Chart.yaml` exists** in the repo. No Chart.yaml →
  no Application, silently.
- The Application's source is your repo at path `<env>/helm` — a normal
  Helm chart: `Chart.yaml` + `values.yaml` + `templates/`.
- Sync is automated with `prune: false` / `selfHeal: false`: pushes
  apply new/changed resources, but **removals are not pruned
  automatically**. After deleting a template, commit and push, then run from
  the project repo:

  ```bash
  EXPECTED_REVISION="$(git rev-parse HEAD)"
  argocd app get argocd/<repo>-chart --hard-refresh --grpc-web -o json \
    | jq -e --arg revision "$EXPECTED_REVISION" \
        '.status.sync.revisions | index($revision) != null' >/dev/null
  argocd app sync argocd/<repo>-chart --prune --grpc-web
  ```

  The revision check must succeed first. Then verify the deleted resource is
  actually `NotFound`; a successful sync or `Synced/Healthy` alone is not
  proof of prune.
- Inside templates, `.Release.Name` is `<repo>-chart` and
  `.Release.Namespace` is your project namespace.

The starter seeds the skeleton with chart name `<project>-<env>` and an
empty `templates/.gitkeep` — delete the `.gitkeep` when you add real
templates. An empty chart is a healthy no-op Application.

> **Gotcha:** Helm treats template files whose names start with `_`
> (e.g. `_helpers.tpl`, `_anything.yaml`) as partials — they render
> **nothing**. Name real templates without a leading underscore.

## Platform values available to your templates

The Application injects a `global` values block you can consume as
`.Values.global.*` (inspect the full set in ArgoCD → your `-chart` app →
Parameters). Most useful:

| Value | Meaning |
|---|---|
| `global.org` / `global.env` / `global.clusterName` | Identity of where you're running |
| `global.clusterDomain` / `global.globalDomain` | Hostname bases (`<cluster>.local.<env>.<org>.ingress.sh` / `global.<env>.<org>.ingress.sh`) |
| `global.ingress.ingressClassName` | Ingress class to use |
| `global.ingress.issuerAnnotations` | cert-manager annotations for TLS (`toYaml` them onto your Ingress) |
| `global.storageClassName` / `global.dbStorageClassName` | Storage classes for PVCs |
| `global.standby` / `global.recovery` | Skip cert/TLS blocks on standby/recovery clusters |

## Hard limits (enforced by the AppProject, not convention)

- **Namespace is forced.** The Application deploys to the namespace named
  after your repo, and the AppProject's only allowed destination is that
  namespace. Cross-namespace resources are rejected at sync time. Don't
  set `metadata.namespace` to anything else; don't rely on
  `CreateNamespace` (it's off — the namespace already exists).
- **No cluster-scoped resources** by default: `clusterResourceWhitelist`
  is empty, so CRDs, ClusterRoles, PriorityClasses, etc. fail to sync.
  All *namespaced* kinds are allowed. Needing cluster scope is the
  `request-trust` conversation.
- **Pod Security `baseline`** on the namespace by default: no privileged
  containers, no hostPath/hostNetwork/hostPID, no extra capabilities.
  Trusted projects get `privileged` — again, `request-trust`.
- **Sources are pinned** to your repo (and the platform's charts repo);
  you can't point the Application elsewhere.

## Minimal example

`dev/helm/Chart.yaml` (seeded for you):

```yaml
apiVersion: v2
name: my-app-dev
type: application
version: 0.1.0
```

`dev/helm/templates/servicemonitor.yaml`:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: {{ .Release.Namespace }}-metrics
spec:
  selector:
    matchLabels:
      platform.lwsa.tech/service: api
  endpoints:
    - port: http
      path: /metrics
```

Push, then check the `<repo>-chart` app in ArgoCD (or
`argocd app get argocd/<repo>-chart --grpc-web`).

## See also

- `author-blueprint` — check whether the blueprint already covers you.
- `request-trust` — cluster-scoped resources / privileged pods.
- Reference monorepo charts: `<env>/charts/` in the public
  <https://github.com/lwsa-tech/platform-demo-workloads> repo
  (same idea, monorepo layout — and note their `_*.yaml` files are
  deliberately inert examples).
