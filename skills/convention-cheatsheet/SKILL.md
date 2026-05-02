---
name: convention-cheatsheet
description: >-
  Use this skill whenever a developer asks how the platform turns blueprint
  YAML into Kubernetes resources, what the defaults are, what env vars are
  auto-injected, what plan sizes mean, how ingress hostnames are formed, how
  custom domains work, how RBAC maps to AppProjects, how Slack alerting is
  wired, or how project lifecycle (delete/rename) is handled. This is the
  single source of truth for the load-bearing conventions baked into the
  render chart; every other skill defers to it.
---

# Platform Conventions Cheat Sheet

Source of truth: `~/platform-charts/charts/render/templates/`. The numbers and
field names below are extracted directly from the render chart and the
blueprint JSON Schema (`~/platform-static/schemas/blueprint.json`). When in
doubt, read the template — this skill is regenerated from those files.

## 1. Blueprint structure

A blueprint is a single YAML file at `<env>/blueprint.yaml` per project
repo. Top-level keys (all optional except `name`):

| Key | Renders into |
|---|---|
| `name` | The Kubernetes Namespace and the AppProject |
| `users.view` | AppProject `read-only` role + namespace `view` RoleBinding |
| `users.debug` | AppProject `debug` role + namespace `debug` RoleBinding (includes `pod/exec`) |
| `services` | Deployment + ClusterIP Service + CiliumNetworkPolicy |
| `dbServers` | CR for the matching operator (CNPG / PXC / PSMDB / FerretDB / Dragonfly / RabbitMQ) |
| `secrets` | Sealed-secret-backed Kubernetes Secrets |
| `volumes` | PVC (gp3, RWO by default) |
| `cronjobs` | CronJob + per-job CiliumNetworkPolicy |
| `jobs` | Run-once Job + CiliumNetworkPolicy |
| `slack.channel` | AlertmanagerConfig in the project namespace |

## 2. Plans (CPU / memory tiers)

Source: `~/platform-modules/common/variables.tf` `local.plans`.

| Plan | Requests CPU / mem | Limits CPU / mem |
|---|---|---|
| femto | 10m / 128Mi | 125m / 128Mi |
| pico | 20m / 256Mi | 250m / 256Mi |
| nano | 40m / 512Mi | 500m / 512Mi |
| micro | 75m / 1Gi | 1 / 1Gi |
| small | 150m / 2Gi | 1 / 2Gi |
| medium | 300m / 4Gi | 2 / 4Gi |
| large | 600m / 8Gi | 2 / 8Gi |
| xlarge | 1200m / 16Gi | 4 / 16Gi |
| 2xlarge | 2500m / 32Gi | 8 / 32Gi |
| 4xlarge | 5 / 64Gi | 16 / 64Gi |

Rule of thumb: pick the smallest plan that fits steady-state. Memory limit
== request, so OOM is hard; CPU limit is generous, so bursts don't throttle.

## 3. Auto-injected env vars per dbServer type

Source: `~/platform-charts/charts/render/templates/_podtemplatespec.yaml`.

When a service / cronjob / job declares `envVarsFrom.dbServers[]`, the render
chart injects the following env vars into its container:

### `pxc` (Percona XtraDB / MySQL)
`DB_HOST`, `DB_HOST_READ`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`,
`DATABASE_URL` (`mysql://$DB_USER:$DB_PASSWORD@$DB_HOST:3306/$DB_NAME`).

### `cnpg` (CloudNativePG / Postgres)
`DB_HOST`, `DB_HOST_READ`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`,
`DATABASE_URL` (`postgres://...`).

### `psmdb` (Percona Server for MongoDB)
`MONGODB_HOST`, `MONGODB_USERNAME`, `MONGODB_PASSWORD`, `MONGODB_DATABASE`,
`MONGODB_URI` (`mongodb://...?authMechanism=PLAIN`).

### `ferretdb` (Postgres-backed Mongo wire-protocol)
Same shape as `psmdb`; `MONGODB_URI` lacks the `authMechanism=PLAIN` query.

### `dragonfly` (Redis-compatible cache)
`REDIS_HOST`, `REDIS_PASSWORD`, `REDIS_URL`. When `memcached.enabled: true`,
also `MEMCACHED_HOST` (alias of `REDIS_HOST`).

### Renaming
Use `envVarsFrom.dbServers[].mappings: { APP_VAR: PLATFORM_VAR }` to expose
the same value under a name your app expects (e.g. WordPress wants
`WORDPRESS_DB_NAME`).

## 4. Sealed Secrets

The only secret-storage mechanism in scope. `secrets:` items become K8s
`Secret` resources in the project namespace; consumed via
`envVarsFrom.secrets[].mappings`.

- **One key pair per cluster.** A value sealed for cluster A cannot be
  decrypted in cluster B.
- **Cert source.** The landing zone exposes the per-env cert via
  `POST /api/orgs/{org}/envs/{env}/seal` (server-side seal) and via the
  Pointers page (cert PEM, copyable). The cert lives in
  `terragrunt output -json config | jq '.envs.<env>.sealed_secrets.cert_pem'`
  in the org's terragrunt project.
- **Scope.** Default is `strict` (bound to namespace + name). Use
  `namespace-wide` only when you need to rename the consuming Secret;
  `cluster-wide` only for genuinely shared values.
- **Plaintext is never persisted.** Sealing happens server-side on the
  landing zone and audit-logs the operator.

See the `seal-secret` skill for the workflow.

## 5. Network policies (Cilium)

- **Ingress default**: allow from anything in the same Kubernetes cluster.
- **Egress default**: allow-all unless `egress.enabled: false` (then only
  the explicitly listed allowed targets).
- **Inter-namespace traffic** uses the auto-applied pod labels:
  `platform.lwsa.tech/service`, `platform.lwsa.tech/cronjob`,
  `platform.lwsa.tech/job`. Pair with `allowFrom` / `allowTo` on the
  target / source side (never both — pick one direction).
- **Exposing via LoadBalancer**: setting `expose.enabled: true` on a
  `service` or `additionalPort` injects `world` + `remote-node` ingress
  rules. Always pair with `sourceRanges` for non-public services.

## 6. Ingress and custom domains

- **Default hostnames** (rendered automatically when `ingress.enabled: true`):
  - Cluster-local: `<service>.<namespace>.<cluster>.<env>.<org>.ingress.sh`.
  - Active-cluster (failover-aware): `<service>.<namespace>.global.<env>.<org>.ingress.sh`.
- **Custom hostnames**: list under `services[].ingress.hosts`. Each must
  CNAME to `<service>.<namespace>.global.<env>.<org>.ingress.sh` — never to
  a cluster-specific name. cert-manager mints a Let's Encrypt cert
  automatically once the CNAME chain resolves.
- **Standby / recovery clusters emit no certs**, by design. Custom-domain
  validation happens only against the active cluster.

See the `custom-domain` skill for the exact CNAME template.

## 7. Volumes and backups

- **PVCs** are gp3 / RWO by default. `replicas: 1` is mandatory on any
  workload that mounts a volume.
- **`ownership: "uid:gid"`** on a volume injects a `chown` init container.
- **All PVCs are auto-included in the k8up backup schedule** (default:
  hourly randomized within the hour, 2-day retention).
- **DB-server backups** use the operator's native flow: CNPG via the Barman
  Cloud Plugin, PXC / PSMDB via their respective operators.
- **Restore** = `dbServer.restoreFrom.name`, which clones from a coexisting
  db-server of the same type. Failures only surface when the restore Job
  runs — test in a non-prod env first.

## 8. AppProject scoping and trust

Source: `~/platform-charts/charts/platform-project/templates/`.

- **Default**: AppProject is namespace-scoped. PSS label is `restricted`.
  Cluster-scoped resources (CRDs, ClusterRoles, etc.) cannot be created
  from the project's blueprint or `<env>/helm/`.
- **Trusted projects** (operator decision, listed in the cluster's
  `trusted_projects` set) get PSS `privileged` and
  `clusterResourceWhitelist: [*/*]`. Used sparingly — see the
  `request-trust` skill.
- **`users.view`** → AppProject `read-only` role + namespace `view`
  RoleBinding (read everything in the namespace; no exec).
- **`users.debug`** → AppProject `debug` role + namespace `debug`
  RoleBinding. Includes `pods/exec`. This is the path for `db-shell`
  workflows.

## 9. Slack alerting

`slack.channel` populates the per-namespace AlertmanagerConfig. Two
prerequisites are out of band of the blueprint:

1. The channel must exist in the workspace.
2. The Alertmanager webhook must be installed in the channel by an op.

A blueprint-only change cannot create the channel.

## 10. Container images and the registry

- The platform's preferred registry is whatever the org's SCM provider's
  integrated registry is (GitLab `<group>.platform.lwsa.tech:5050`, GitHub
  `ghcr.io/<org>`, AzDO ACR per-project). The landing zone surfaces the
  per-env registry URL on the Pointers page.
- **Same SCM token grants registry push.** A token with the elevated repo
  scopes (see `scm.tf:13-29`) implicitly authenticates pushes to the
  matching registry scope. No separate registry credential is needed.
- The `images-and-registry` skill walks the build → push → blueprint-bump
  loop.

## 11. Project lifecycle

- **Create** = New Project on the landing zone (or `create-project` skill).
  Seeds README, `.gitignore`, `<env>/blueprint.yaml`, `<env>/helm/`.
- **Update** = edit `blueprint.yaml`, push, ArgoCD syncs.
- **Delete** = delete the SCM repo. ArgoCD prunes everything that the
  blueprint produced (Namespace, AppProject, Secrets, PVCs — yes, including
  data-bearing PVCs). There is no undelete.
- **No rename, no transfer.** Renaming would break ArgoCD's
  ApplicationSet generator and the namespace; transferring across orgs
  would break the SCM-token / AppProject mapping.

## 12. Where to look next

- Per-section deep dive: `author-blueprint` skill.
- Sealing values: `seal-secret` skill.
- Image push: `images-and-registry` skill.
- Custom domain CNAMEs: `custom-domain` skill.
- DB shell: `db-shell` skill.
- Common failure modes: `troubleshoot` skill.
