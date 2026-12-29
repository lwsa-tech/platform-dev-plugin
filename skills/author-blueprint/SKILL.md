---
name: author-blueprint
description: >-
  Use this skill when a developer asks how to write or extend a
  blueprint.yaml — adding services, dbServers, searches, messageBrokers,
  secrets, configmaps, cronjobs, jobs, volumes, users, or alerting — or
  asks what a specific blueprint field does. Walks every top-level section
  against the public JSON Schema
  (https://raw.githubusercontent.com/lwsa-tech/platform-static/main/schemas/blueprint.json) with
  worked examples taken from the demo workloads (portal, kanban, nextcloud,
  broker, utilities).
---

# Author a Blueprint

A blueprint is one YAML file at `<env>/blueprint.yaml` in your project
repo. ArgoCD feeds it as Helm values to the platform's render chart, which
expands it into Kubernetes resources. The authoritative spec is the JSON
Schema; start every blueprint with:

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/lwsa-tech/platform-static/main/schemas/blueprint.json
```

The schema sets `additionalProperties: false` everywhere — unknown keys
are validation errors, so keep the schema line in place and let your
editor flag typos. There are **no required top-level keys**; every section
is optional. The namespace and AppProject take their name from the **repo
name**, not from the blueprint.

Top-level keys:

| Key | Renders into |
|---|---|
| `services` | Deployment + ClusterIP Service (+ Ingress, LB) + CiliumNetworkPolicy |
| `cronjobs` | CronJob + CiliumNetworkPolicy |
| `jobs` | Run-once Job (optionally an ArgoCD hook) |
| `dbServers` | Operator CR: PXC / CNPG / Dragonfly / PSMDB / FerretDB |
| `searches` | Elasticsearch (ECK) + optional Kibana |
| `messageBrokers` | RabbitMQ cluster |
| `volumes` | PVC (RWO, auto-backed-up by k8up) |
| `configmaps` | ConfigMap |
| `secrets` | SealedSecret (see `seal-secret` skill) |
| `alerting` | AlertmanagerConfig routing namespace alerts to Slack |
| `users` | `view` / `debug` RoleBindings + ArgoCD AppProject roles |
| `datacenter` | Lets the project's pods call the org's data centre (linked environments only) |

Plans (CPU/mem tiers) shared by everything that runs a container:
`pico, nano, micro, small, medium, large, xlarge, 2xlarge, 4xlarge` —
sizes in `convention-cheatsheet` §2.

## services[]

Required: `name`, `image`, `plan`. Everything else opts in:

- `port` — container port; default **10000**, always injected as env var
  `PORT`. Set it when the image hardcodes its own port.
- `replicas` — default 1. Must stay 1 when `mountVolumes` is set (PVCs
  are RWO). Mounting a volume also switches the Deployment strategy to
  Recreate.
- `command` / `args` — override ENTRYPOINT / CMD.
- `envVars` — plain `KEY: value` map.
- `envVarsFrom` — inject from other blueprint objects, each with optional
  `mappings: { APP_VAR: PLATFORM_VAR }` to rename:
  - `dbServers[] {name, type, mappings}` — type ∈ `pxc, cnpg, dragonfly,
    psmdb, ferretdb`. Injected vars per type: `convention-cheatsheet` §3.
  - `secrets[] {name, mappings}` — omit mappings to inject all keys.
  - `configMaps[] {name, mappings}`
  - `searches[] {name, type: elasticsearch, mappings}` →
    `ELASTICSEARCH_HOST/PORT/USER/PASSWORD/URL`.
  - `messageBrokers[] {name, type: rabbitmq, mappings}` →
    `RABBITMQ_HOST/PORT/USER/PASSWORD/URL`.
- `ingress {enabled, hosts[], sourceRanges[], paths[], from[]}` — HTTPS
  via the platform gateway. Auto-hostnames are always added:
  `<namespace>-<service>.global.<env>.<org>.ingress.sh` (failover-aware)
  and `<namespace>-<service>.<cluster>.local.<env>.<org>.ingress.sh`.
  `hosts` adds custom domains (see `custom-domain` skill); `sourceRanges`
  is an allowlist of caller CIDRs.
  - `paths[] {path, service, sourceRanges[]}` — sends a path prefix of this service's
    hostnames to **another service of the same blueprint**, on that
    service's `port`. Everything no listed path matches keeps going to
    this service. The path is passed on unchanged (no rewrite), `/api`
    matches `/api` and `/api/users` but not `/apix`, and the target needs
    no ingress of its own. See the example below, and the
    `path-routing` skill for what the target must support and for running
    a second version of a service beside the current one.
    `sourceRanges` on a path limits who may call that path only
    (`/admin`, `/sidekiq`), and `service` may then be this same service.
  - `from` — where the service is published: `[internet]` (default),
    `[datacenter]`, or both. See "Data centre" below.
  - `internalHosts` — custom names for the data-centre side, the
    counterpart of `hosts`. See "Data centre" below.
- `healthCheck {path, restart, startupSeconds, enabled}` — how the
  platform decides a pod can take traffic. See "Health checks" below.
- `expose {enabled, sourceRanges[]}` — LoadBalancer for the primary port
  (raw TCP, no TLS termination). Always set `sourceRanges` on anything
  non-public.
- `additionalPorts[] {port, expose}` — extra container ports.
- `mountVolumes[] {name, path, ownership}` — mount a `volumes[]` entry.
  `ownership: "uid:gid"` runs a chown init container.
- `mountConfigMaps[] {name, path}` — keys become files under `path`.
- `allowFrom {services[], cronjobs[]}` / `allowTo {services[]}` —
  cross-namespace Cilium rules; each entry is `{namespace, name}`. Both
  sides are required for traffic to flow: `allowTo` on the caller AND
  `allowFrom` on the receiver — the default egress does not cover other
  namespaces. Same-namespace traffic is always allowed.
- `egress {enabled, toCIDRs[], toFQDNs[]}` — with `enabled: true`,
  declaring `toCIDRs`/`toFQDNs` suppresses the default allow-all rule so
  only the listed destinations (plus the always-on DNS, S3/MinIO and
  intra-namespace) pass; `enabled: false` closes external egress
  entirely and the lists are ignored. `toFQDNs` entries take `pattern`
  (e.g. `'*.ubuntu.com'`) **or** `host`, not both.
- `autoscaling {enabled, minReplicas, maxReplicas, triggers[]}` — KEDA.
  Default trigger (when `triggers` omitted) is CPU at 200% utilization;
  `minReplicas: 0` scales to zero. Trigger shape is KEDA-native:
  `{type, metadata, metricType, name, authenticationRef}`.
- `autoInstrumentation {enabled}` — OTel auto-instrumentation annotations.

Worked example (portal — WordPress with MySQL + cache, renamed env vars):

```yaml
services:
  - name: wp
    image: wordpress:php8.3-apache
    plan: nano
    port: 80
    ingress:
      enabled: true
    envVarsFrom:
      dbServers:
        - name: wp-db
          type: pxc
          mappings:
            WORDPRESS_DB_NAME: DB_NAME
            WORDPRESS_DB_HOST: DB_HOST
            WORDPRESS_DB_USER: DB_USER
            WORDPRESS_DB_PASSWORD: DB_PASSWORD
        - name: cache
          type: dragonfly
```

Path rules example (one hostname, a frontend and its API):

```yaml
services:
  - name: web
    image: registry.example.com/shop/web:1.4.0
    plan: nano
    ingress:
      enabled: true
      paths:
        - path: /api
          service: api        # declared below; its own port is used
  - name: api
    image: registry.example.com/shop/api:2.1.0
    plan: micro
    port: 3000
```

### Health checks

A pod receives traffic, and in a rolling update replaces the previous
version, only once its check passes. A new version that never passes
leaves the previous one serving and the rollout stopped, which is the
point: a broken deploy does not take the app down.

| Service | Check when `healthCheck` is absent |
|---|---|
| `ingress.enabled` or `expose.enabled` | TCP connection to `port` |
| Anything else (workers, consumers) | None |

Declaring `healthCheck` turns the check on for any service and lets you
say more:

- `path: /up` — HTTP GET on `port` instead of the TCP connection; 2xx and
  3xx pass. It is sent with `X-Forwarded-Proto: https`, so an app that
  redirects plain HTTP to HTTPS answers it normally.
- `restart: true` — also **restart** a container that stops passing for
  about a minute, or that does not pass within `startupSeconds` of
  starting (default 180, up to 3600). Off by default: without it a
  failing pod only stops receiving traffic. With it, `path` decides
  restarts, so point it at something that does not depend on a database
  or another service; otherwise an outage there restarts every replica.
- `enabled: false` — no check at all, including the default one.

```yaml
    healthCheck:
      path: /up
      restart: true
      startupSeconds: 300   # slow boot (migrations, cache warm-up)
```

Only the check itself is configurable. Periods, timeouts and thresholds
are fixed by the platform.

### Data centre

Only in environments the platform team has linked to the organisation's
data centre. In any other environment a blueprint that uses these keys is
refused, with a message saying so.

Calling the data centre (databases and internal services on its private
addresses) is one top-level key for the whole project:

```yaml
datacenter:
  egress: true
```

A workload that restricts its own egress with `egress.toCIDRs` still has
to list the data centre's ranges there. On the other side, the
destination sees the address of the data centre's tunnel machines, not
the pod's; firewall rules and database grants there use those addresses.

Being called from the data centre is per service:

```yaml
    ingress:
      enabled: true
      from: [datacenter]            # or [internet, datacenter]
```

| `from` | On the internet | From the data centre |
|---|---|---|
| absent or `[internet]` | Yes | No |
| `[datacenter]` | No | Yes |
| `[internet, datacenter]` | Yes | Yes |

From the data centre the service answers over HTTP and HTTPS on
`<namespace>-<service>.internal.<env>.<org>.ingress.sh` (follows the
active cluster) and
`<namespace>-<service>.<cluster>.internal.<env>.<org>.ingress.sh`. `paths`
and `sourceRanges` apply there too, and `sourceRanges` sees the caller's
real address inside the data centre. `hosts` (custom domains) applies to
the internet side only.

A name of the organisation's own domain on the data-centre side goes in
`internalHosts`:

```yaml
    ingress:
      enabled: true
      from: [datacenter]
      internalHosts:
        - app.corp.example.com
```

The owner of the domain creates two DNS records per name, once (the
`custom-domain` skill has the template); the platform then obtains and
renews the certificate. The name answers over HTTPS, with the same
`paths` and `sourceRanges`; on port 80 it is redirected to HTTPS, while
the generated names above keep answering plain HTTP too. Exact names
only: a wildcard, or a name under `<env>.<org>.ingress.sh`, is refused.

KEDA example (broker — consumer scales on queue length):

```yaml
    autoscaling:
      enabled: true
      triggers:
        - type: rabbitmq
          metadata:
            hostFromEnv: RABBITMQ_URL
            queueName: hello
            queueLength: "5"
```

## dbServers[]

Required: `name`, `type`, `plan`. Types and their rules:

| Type | Engine | `version` | `size` | Notes |
|---|---|---|---|---|
| `pxc` | Percona XtraDB (MySQL) | required — `8.0` or `5.7` | required | client Service `<name>-pxc` |
| `cnpg` | CloudNativePG (Postgres) | required — e.g. `"17"` / `"15.10"` | required | Services `<name>-rw` / `<name>-r` |
| `psmdb` | Percona MongoDB | required — `7.0` or `8.0` | required | plan ≥ `micro`; Service `<name>-mongos` |
| `ferretdb` | Mongo wire-protocol on Postgres | required | required | Service `<name>-ferretdb` |
| `dragonfly` | Redis-compatible in-memory | — | forbidden | Service `<name>` |

- `replicas` — 1..3, default 1. cnpg accepts 1 or 3 (>1 enables sync
  replication); pxc/psmdb spread replicas with anti-affinity.
- `pause: true` — hibernate (pxc/cnpg/psmdb/ferretdb only).
- `expose {enabled, sourceRanges[]}` — LoadBalancer for external access.
  Always restrict `sourceRanges`.
- `restoreFrom {name}` — clone from a coexisting db-server of the same
  type that has backups. The source must exist at render time; failures
  surface only when the restore Job runs. For `cnpg` / `ferretdb` the
  source may also be a deleted database whose backups are still in the
  bucket; the new database needs a different name.
  **The restored database has no backup while `restoreFrom` is in the
  blueprint**: once the restore finished and the data is checked, remove
  the field and push. Always tell the developer about this second step.
- **`cnpg` / `ferretdb` names are single-use.** A deleted database's
  backups stay in the bucket, so a new database under the same name is
  refused at sync (`Job/<name>-reuse-check` fails and nothing is created).
  Give every new database a name this project has never used. Existing
  databases are not affected by later syncs or edits.
- Dragonfly-only: `memcached {enabled}` (adds `MEMCACHED_HOST`, port
  11211), `snapshot {enabled, size}` (5-minute snapshots to a PVC),
  `passwordAuth {enabled}` (auto-generates `REDIS_PASSWORD`).
- cnpg-only: `extensions[]` (e.g. `pgvector`, `pg_trgm`) and
  `postgresqlConf` map (e.g. `max_connections: "100"`).

```yaml
dbServers:
  - name: wp-db
    type: pxc
    version: "8.0"
    plan: micro
    size: 10Gi
    replicas: 3
  - name: cache
    type: dragonfly
    plan: nano
    replicas: 2
    memcached:
      enabled: true
    snapshot:
      enabled: true
      size: 2Gi
```

## searches[]

Elasticsearch via ECK. Required: `name`, `type: elasticsearch`,
`version`, `nodes`. `nodes.master` and `nodes.data` each take
`{replicas, plan, size}` (master replicas default 3 — keep it odd).
Optional `dashboard {enabled, plan, replicas, sourceRanges}` deploys
Kibana. Endpoint: `<name>-es-http:9200`; creds are injected via
`envVarsFrom.searches`.

## messageBrokers[]

RabbitMQ. Required: `name`, `type: rabbitmq`, `plan` (≥ `micro`),
`size`. `replicas` defaults to 3. Client Service `<name>-rabbitmq`;
creds Secret `<name>-rabbitmq-default-user`, injected via
`envVarsFrom.messageBrokers`.

## volumes[]

Required: `name`, `size` (e.g. `10Gi`). Renders a gp3 RWO PVC,
auto-included in the k8up backup schedule. `restoreFrom {name}` restores
from a restic snapshot of another volume; as with databases, the volume has
no backup until `restoreFrom` is removed after the restore. Mount via
`services[].mountVolumes` — and remember `replicas: 1`.

## configmaps[] and secrets[]

```yaml
configmaps:
  - name: app-config
    data:
      config.ini: |
        [main]
        debug = false

secrets:
  - name: api-keys
    namespace: <your-namespace>   # must equal the project namespace
    data:
      STRIPE_KEY: AgB...          # kubeseal ciphertext, never plaintext
```

ConfigMap keys become filenames when mounted (`mountConfigMaps`) or env
vars when injected (`envVarsFrom.configMaps`). Secret values are sealed
ciphertext — produce them with the `seal-secret` skill; the seal output
is paste-ready for this exact shape.

## cronjobs[] and jobs[]

`cronjobs[]` require `name`, `image`, `plan`, `schedule` (5-field cron).
They support the same container fields as services (env vars, mounts,
`allowTo`, `egress`) but nothing traffic-receiving (no ingress/expose/
replicas/autoscaling).

`jobs[]` require `name`, `image`, `plan`. Optional `hook` makes the Job
an ArgoCD sync hook: `PreSync | Sync | Skip | PostSync | SyncFail |
PostDelete` — use `PostSync` for migrations that must run after each
deploy. Hooked jobs are cleaned up automatically (finished Jobs get a
3-day TTL cluster-wide); un-hooked jobs persist as regular resources.

## alerting

```yaml
alerting:
  enabled: true
  slack:
    channel: "#my-app-alerts"
```

Routes the namespace's Prometheus alerts to Slack. Two out-of-band
prerequisites, both the developer's: the channel must exist, and it must
have invited the Platform's alert bot (type `/invite @K8s Alerts Bot` in
the channel). A channel without the bot loses the alerts silently
(`convention-cheatsheet` §9).

## users

```yaml
users:
  view:
    - colleague@lwsa.tech
  debug:
    - you@lwsa.tech
```

`view` = read-only in the namespace + ArgoCD get/sync. `debug` = view +
`pods/exec`, port-forward, read Secrets, scale, and ArgoCD cascade
delete. Details in `convention-cheatsheet` §8; the `db-shell` skill
depends on `debug`.

## Where to look next

- Worked examples: the public
  <https://github.com/lwsa-tech/platform-demo-workloads> repo
  (`{dev,staging}/blueprints/`) — `portal` (WordPress+PXC+Dragonfly),
  `kanban` (Wekan+PSMDB+volume), `nextcloud` (CNPG+Dragonfly), `broker`
  (RabbitMQ+KEDA), `utilities` (Elasticsearch, cronjobs, jobs, sealed
  secrets, cnpg tuning).
- Defaults, plans, injected env vars: `convention-cheatsheet`.
- Raw resources the blueprint can't express: `helm-chart-author`.
