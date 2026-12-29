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

Source of truth: the render chart templates (`charts/render/templates/` in
the platform-internal `platform-charts` repo, not accessible to
developers). The numbers and field names below are extracted directly from
the render chart and from the public blueprint JSON Schema
(<https://raw.githubusercontent.com/lwsa-tech/platform-static/main/schemas/blueprint.json>).
This skill is regenerated from those files — treat it as the reference.

## 1. Blueprint structure

A blueprint is a single YAML file at `<env>/blueprint.yaml` per project
repo. All top-level keys are optional; the Namespace and AppProject take
their name from the **repo name**, not from the blueprint. Top-level keys:

| Key | Renders into |
|---|---|
| `users.view` | AppProject `view` role + namespace `view` RoleBinding |
| `users.debug` | AppProject `debug` role + namespace `debug` RoleBinding (includes `pods/exec`) |
| `services` | Deployment + ClusterIP Service + CiliumNetworkPolicy |
| `dbServers` | CR for the matching operator (CNPG / PXC / PSMDB / FerretDB / Dragonfly) |
| `searches` | Elasticsearch (ECK) + optional Kibana |
| `messageBrokers` | RabbitMQ cluster |
| `secrets` | Sealed-secret-backed Kubernetes Secrets |
| `configmaps` | ConfigMap |
| `volumes` | PVC (gp3, RWO by default) |
| `cronjobs` | CronJob + per-job CiliumNetworkPolicy |
| `jobs` | Run-once Job (optionally an ArgoCD hook) |
| `alerting.slack.channel` | AlertmanagerConfig routing the namespace's alerts to Slack |
| `datacenter.egress` | Namespace label that lets the project's pods call the org's data centre (§6) |

## 2. Plans (CPU / memory tiers)

Source: `local.plans` in the platform-internal `platform-modules` repo. The
blueprint schema exposes `pico` through `4xlarge` (a smaller `femto` tier
exists platform-side but is not selectable in blueprints).

| Plan | Requests CPU / mem | Limits CPU / mem |
|---|---|---|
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

Source: `_podtemplatespec.yaml` in the render chart (platform-internal
`platform-charts` repo).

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
  `POST /api/orgs/{org}/envs/{env}/seal` (server-side seal) and in the
  "Sua organização" chapter (cert PEM, copy or download). The cert lives in
  `terragrunt output -json config | jq '.envs.<env>.sealed_secrets.cert_pem'`
  in the org's terragrunt project.
- **Scope.** Default is `strict` (bound to namespace + name). Use
  `namespace-wide` only when you need to rename the consuming Secret;
  `cluster-wide` only for genuinely shared values.
- **Plaintext is never persisted.** Sealing happens server-side on the
  landing zone and audit-logs the operator.

See the `seal-secret` skill for the workflow.

## 5. Network policies (Cilium)

- **Ingress default**: allow from the same namespace (plus platform
  entities: Prometheus scraping, the platform gateway for services with
  `ingress`).
  Cross-namespace traffic is blocked unless declared.
- **Egress default**: allow-all to outside the cluster, plus the
  always-on DNS, S3/MinIO and same-namespace traffic. Declaring
  `toCIDRs`/`toFQDNs` (with `enabled: true`) replaces the allow-all rule
  with only the listed destinations; `enabled: false` closes external
  egress entirely (the lists are ignored). Other namespaces are NOT
  covered by the default — they require `allowTo`.
- **Inter-namespace traffic** uses the auto-applied pod labels:
  `platform.lwsa.tech/service`, `platform.lwsa.tech/cronjob`,
  `platform.lwsa.tech/job`. Both sides are required: `allowTo` on the
  source AND `allowFrom` on the target.
- **Exposing via LoadBalancer**: setting `expose.enabled: true` on a
  `service` or `additionalPort` injects `world` + `remote-node` ingress
  rules. Always pair with `sourceRanges` for non-public services.

## 6. Ingress and custom domains

- **Default hostnames** (rendered automatically when `ingress.enabled: true`):
  - Cluster-local: `<namespace>-<service>.<cluster>.local.<env>.<org>.ingress.sh`.
  - Active-cluster (failover-aware): `<namespace>-<service>.global.<env>.<org>.ingress.sh`.
- **Custom hostnames**: list under `services[].ingress.hosts`. Each must
  CNAME to `<namespace>-<service>.global.<env>.<org>.ingress.sh` — never
  to a cluster-specific name. cert-manager mints a Let's Encrypt cert
  automatically (HTTP-01) once the CNAME chain resolves.
- **Standby / recovery clusters emit no certs**, by design. Custom-domain
  validation happens only against the active cluster.
- **Path rules** (`services[].ingress.paths[] {path, service, sourceRanges}`): a path
  prefix of the service's hostnames goes to another service of the same
  blueprint, on that service's `port`, without rewriting. The longest
  matching prefix wins; everything else stays with the service that owns
  the ingress. The rules live in the same route, so they cover every
  hostname of the service (custom ones included).
- **Who may call a path**: a path follows the `sourceRanges` of the
  service that owns the ingress. With a `sourceRanges` of its own, that
  list replaces the service's for that path only. The `sourceRanges` of
  the **target** service never apply to the path: they guard the target's
  own hostnames.
  Skill: `path-routing`.

See the `custom-domain` skill for the exact CNAME template.

### Health checks

- A service with `ingress.enabled` or `expose.enabled` gets a readiness
  check by default: a TCP connection to `port`. Other services get none
  unless they declare `healthCheck`.
- `healthCheck.path` makes it an HTTP GET (2xx/3xx pass, sent with
  `X-Forwarded-Proto: https`).
- Readiness never restarts anything. `healthCheck.restart: true` adds the
  two checks that do: a container failing for about a minute is
  restarted, and so is one that does not pass within `startupSeconds`
  (default 180).
- `healthCheck.enabled: false` removes every check.
- Jobs and cronjobs have no health check.

### Data centre (linked environments only)

- `datacenter.egress: true` labels the Namespace
  `platform.lwsa.tech/datacenter-egress=true`. The platform routes what
  the pods of labelled namespaces send to the data centre's ranges
  through a private tunnel, and denies those ranges to every other
  namespace. The project's own network policies do not change.
- `services[].ingress.from` lists where a service is published:
  `internet` (default), `datacenter`, or both. `datacenter` adds a second
  route, `<service>-internal`, on an internal gateway that only the data
  centre reaches, over HTTP and HTTPS.
- Internal hostnames:
  `<namespace>-<service>.internal.<env>.<org>.ingress.sh` (active
  cluster) and
  `<namespace>-<service>.<cluster>.internal.<env>.<org>.ingress.sh`.
- Custom names on the internal side go in
  `services[].ingress.internalHosts` (`ingress.hosts` is the internet
  side only). Each name needs two DNS records in the organisation's own
  domain, created once:
  - `<name>  CNAME  <namespace>-<service>.internal.<env>.<org>.ingress.sh`
  - `_acme-challenge.<name>  CNAME  <name>.acme.<env>.<org>.ingress.sh`

  The second lets the platform obtain and renew a Let's Encrypt
  certificate by DNS validation; nothing has to be reachable from the
  internet. The custom names answer over HTTPS only (port 80 redirects),
  on every linked cluster, standby included. Exact names only: no
  wildcard, and no name under the platform's own `<env>.<org>.ingress.sh`.
- In an environment without the link, a blueprint that uses any of these
  keys fails to render.

## 7. Volumes and backups

- **PVCs** are gp3 / RWO by default. `replicas: 1` is mandatory on any
  workload that mounts a volume.
- **`ownership: "uid:gid"`** on a volume injects a `chown` init container.
- **All PVCs are auto-included in the k8up backup schedule**, except while
  the volume has `restoreFrom` (see below). It runs every 6 hours, at a
  minute that differs per project, and keeps the last 2 backups plus one a
  day for 7 days.
- **DB-server backups** use the operator's native flow: CNPG via the Barman
  Cloud Plugin, PXC / PSMDB via their respective operators.
- **Restore** = `dbServer.restoreFrom.name`, which clones from a coexisting
  db-server of the same type. Failures only surface when the restore Job
  runs — test in a non-prod env first.
- **`restoreFrom` turns backups off, on databases and volumes alike.** The
  restored database or volume has no backup for as long as the field is in
  the blueprint. After the restore finishes and the data is checked, remove
  `restoreFrom` (keep the rest of the entry) and push: a database's backups
  start with that sync, a volume's at the next scheduled run. A `cnpg` /
  `ferretdb` pod restarts once. A `restoreFrom` left on a database also
  stops the whole blueprint from rendering if the cluster has to be rebuilt
  in recovery mode.
- **The alert `WithoutBackup`** reports, once a day at about 09:00 Brasília
  time, each database that has gone a day without backup, whatever the
  cause, and each restored volume still left out of the backup.
- **A `cnpg` / `ferretdb` name is never reused.** Each database archives to
  `<namespace>/<release>/cnpg/<name>` in the cluster's backup bucket, and
  that path outlives the database. On every sync a hook
  (`Job/<name>-reuse-check`) lets an existing database through without
  looking at the bucket; for a database that does not exist yet it requires
  the path to be empty, and otherwise fails the sync before anything is
  created. The fix is a new name (plus `restoreFrom.name: <old name>` to
  bring the old data back).

## 8. AppProject scoping and trust

Source: the `platform-project` chart (platform-internal `platform-charts`
repo).

- **Default**: AppProject is namespace-scoped
  (`clusterResourceWhitelist: []`). PSS label is `baseline`.
  Cluster-scoped resources (CRDs, ClusterRoles, etc.) cannot be created
  from the project's blueprint or `<env>/helm/`.
- **Trusted projects** (operator decision, listed in the env's
  `trusted_projects` set) get PSS `privileged` and
  `clusterResourceWhitelist: [*/*]`. Used sparingly — see the
  `request-trust` skill.
- **`users.view`** → AppProject `view` role (get/sync app, read logs) +
  namespace `view` RoleBinding (read everything except Secrets; no exec).
- **`users.debug`** → all of view, plus a `debug` RoleBinding
  (`pods/exec`, `pods/portforward`, read Secrets, scale) and the ArgoCD
  `debug` role (actions, exec, cascade delete). This is the path for
  `db-shell` workflows and for project teardown.

## 9. Slack alerting

`alerting.slack.channel` (with `alerting.enabled: true`) populates the
per-namespace AlertmanagerConfig. Two prerequisites are out of band of
the blueprint, and both are the developer's; no operator is involved:

1. The channel must exist in the workspace. The developer creates it.
2. The channel must have invited the Platform's alert bot,
   `K8s Alerts Bot`: type `/invite @K8s Alerts Bot` in the channel. The
   platform posts as that bot, with its token; there is no webhook to
   install.

A blueprint-only change can do neither. Until both hold, the project's
alerts are lost silently: Slack answers `channel_not_found` to the
platform (for a missing channel and for one the bot cannot see alike),
and the developer sees no error anywhere.

## 10. Container images and the registry

- The platform's preferred registry is whatever the org's SCM provider's
  integrated registry is (GitLab `<group>.platform.lwsa.tech:5050`, GitHub
  `ghcr.io/<org>`, AzDO ACR per-project). The landing zone SPA does
  not display a registry URL. `get_cluster_info` may include an
  `env.registry` field: that is the SCM provider's integrated registry,
  which can differ from the one the cluster pulls from. Ask an operator
  when in doubt.
- **Same SCM token grants registry push.** A token with the elevated repo
  scopes implicitly authenticates pushes to the matching registry scope.
  No separate registry credential is needed.
- The `images-and-registry` skill walks the build → push → blueprint-bump
  loop.

## 11. Project lifecycle

- **Create** = New Project on the landing zone (or `create-project` skill).
  Seeds README, `.gitignore`, `<env>/blueprint.yaml`, `<env>/helm/`.
- **Update** = edit `blueprint.yaml`, push, ArgoCD syncs (removals need
  a verified explicit sync with `--prune`; use the sequence below).
- **Delete** = explicit three-step teardown: delete the SCM repo (stops
  rediscovery — by itself it removes **nothing** from the cluster), then
  `argocd app delete` the workload apps (`-blueprint`, `-chart`) with
  `--cascade`, then the `-platform` app last. Destroys Namespace,
  AppProject, Secrets and data-bearing PVCs; there is no undelete. Full
  procedure and the reasons for the ordering: `project-lifecycle` skill.
- **No rename, no transfer.** Renaming would break ArgoCD's
  ApplicationSet generator and the namespace; transferring across orgs
  would break the SCM-token / AppProject mapping.

### Verified prune after a removal

Run this from the project repo after committing and pushing the removal:

```bash
EXPECTED_REVISION="$(git rev-parse HEAD)"
argocd app get argocd/<repo>-blueprint --hard-refresh --grpc-web -o json \
  | jq -e --arg revision "$EXPECTED_REVISION" \
      '.status.sync.revisions | index($revision) != null' >/dev/null
argocd app sync argocd/<repo>-blueprint --prune --grpc-web
```

The `jq` check must succeed before the prune. Blueprint Applications are
multi-source, so use the revisions array; a bare `--revision` is ambiguous.
Afterward, verify the removed resource itself is `NotFound` and that no
resource still requires pruning:

```bash
argocd app get argocd/<repo>-blueprint --grpc-web -o json \
  | jq -e '[.status.resources[]?
      | select(.requiresPruning == true and .hook != true)] | length == 0'
kubectl get <kind> <removed-name> -n <namespace>
# expect: Error from server (NotFound)
```

`.hook != true` leaves out the jobs that ArgoCD runs as a step of each
sync: one of the blueprint's `jobs` with a `hook`, or a check of the
platform's own. A finished one can stay in the namespace for a while.
ArgoCD marks it `requiresPruning`, but a prune never deletes it, so it
says nothing about the removal.

For a project Helm Application, use `<repo>-chart`; the same revisions-array
check works. Repeat the complete sequence against each affected cluster. A
zero exit code or `Synced/Healthy` alone is not proof that a resource was
pruned.

## 12. Where to look next

- Per-section deep dive: `author-blueprint` skill.
- Sealing values: `seal-secret` skill.
- Image push: `images-and-registry` skill.
- Custom domain CNAMEs, public and internal: `custom-domain` skill.
- DB shell: `db-shell` skill.
- Common failure modes: `troubleshoot` skill.
