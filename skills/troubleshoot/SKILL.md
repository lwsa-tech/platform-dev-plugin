---
name: troubleshoot
description: >-
  Use this skill when a developer reports a deployment problem on the
  platform — ArgoCD app stuck OutOfSync or Degraded, sealed secret won't
  decrypt, pods Pending or CrashLooping, image pull errors, ingress
  returning 404 / cert-manager not minting a cert, custom domain not
  resolving, restore failing, a database refused because its name was used
  before (`<db>-reuse-check`), alerts not reaching Slack, cross-namespace
  traffic blocked, RWO volume blocking a multi-replica rollout, pod
  rejected by Pod Security, or a namespace stuck Terminating. Maps each
  symptom to the underlying cause and the fix.
---

# Troubleshoot

First moves for almost anything:

```bash
argocd app get argocd/<repo>-blueprint --grpc-web --hard-refresh   # what does GitOps think?
kubectl get pods -n <namespace>                                    # what is actually running?
kubectl describe pod <pod> -n <namespace>                          # events tell the story
kubectl logs <pod> -n <namespace> [--previous]
```

`users.view` suffices for all of the above. Grafana (link on each cluster
card in the landing zone's "Sua organização" chapter) has the namespace's
metrics and logs.

## ArgoCD

**App stuck OutOfSync after a push.** Hard-refresh (command above). If
it stays OutOfSync because you *removed* something from the blueprint:
the platform syncs with `prune: false`. From the project repo, confirm the
cleanup commit before pruning:

```bash
EXPECTED_REVISION="$(git rev-parse HEAD)"
argocd app get argocd/<repo>-blueprint --hard-refresh --grpc-web -o json \
  | jq -e --arg revision "$EXPECTED_REVISION" \
      '.status.sync.revisions | index($revision) != null' >/dev/null
argocd app sync argocd/<repo>-blueprint --prune --grpc-web
```

Then query the removed Kubernetes resource directly and require `NotFound`.
`successfully synced` or `Synced/Healthy` alone does not prove it was pruned.

**"resource ... is not permitted in project ..." on sync.** Your
`<env>/helm/` chart is templating a cluster-scoped resource (CRD,
ClusterRole, ...) or targeting another namespace. Cluster scope needs
trust — see `request-trust`. Another namespace is never allowed.

**`<repo>-chart` app doesn't exist.** The Application is only generated
when `<env>/helm/Chart.yaml` exists on the default branch. Also check
template filenames: files starting with `_` are Helm partials and render
nothing.

**App Healthy but my change isn't live.** You re-pushed a mutable image
tag (`latest`) — the manifest didn't change, so nothing rolled. Use
immutable tags; see `images-and-registry`.

## Pods

**Pending.** `kubectl describe pod` and read the events:
- `Multi-Attach error` / `volume ... already used by` — an RWO volume is
  attached elsewhere. Usually `replicas > 1` with `mountVolumes` (must
  be 1), or a stuck old pod still holding the volume.
- `Insufficient cpu/memory` — plan too large for the nodes, or the
  cluster is scaling up; give the autoscaler a minute, then downsize.

**ImagePullBackOff.** See the table in `images-and-registry`: tag never
pushed / typo; private registry not in the org's node-level credentials
(operator fix — never add `imagePullSecrets` yourself); arm64-only image
(nodes are amd64).

**CrashLoopBackOff.** `kubectl logs --previous`. Platform-specific
causes worth checking before app bugs: the container ignores `PORT`
(default 10000 — set `port:` to what the image actually listens on);
missing env vars because `envVarsFrom` names don't match the dbServer /
secret name; DB not ready yet on first deploy (operators take a few
minutes to bootstrap a new dbServer).

**Pod rejected: `violates PodSecurity "baseline:latest"`.** The workload
wants privileged / hostPath / hostNetwork. Untrusted namespaces enforce
`baseline`; this needs trust — `request-trust`.

**Rollouts briefly take the service down.** Expected when a service
mounts a volume: RWO forces the Recreate strategy (old pod must release
the volume before the new one starts).

**New pod Running but `0/1` Ready; the rollout does not finish.** The
health check is failing, and the previous version keeps serving on
purpose. `kubectl describe pod` shows `Readiness probe failed` with the
reason. Usual causes: the container does not listen on `port` (default
10000 — set `port:` to what the image listens on; a service with
`ingress` or `expose` is checked on it by default); `healthCheck.path`
answers 4xx/5xx or needs authentication; the app binds to `127.0.0.1`
instead of `0.0.0.0`. A service that is published but really must not be
checked can set `healthCheck: {enabled: false}`.

**Container restarts in a loop with `Liveness probe failed` or `Startup
probe failed`.** Only happens with `healthCheck.restart: true`. Startup:
the app needs longer than `startupSeconds` (default 180) to answer the
first time — raise it. Liveness: `healthCheck.path` stopped answering
for about a minute; if that path depends on a database or another
service, an outage there restarts every replica — point it at a path
that only says the process is alive.

## Secrets

**"no key could decrypt secret."** Scope mismatch 90% of the time — the
value was sealed for a different namespace/name than where it landed.
Re-seal with the exact `namespace` + `name` used in the blueprint. The
other 10%: sealed against the wrong env's cert (each env's active
cluster has its own key — dev ciphertext never decrypts in prod).
Details and rotation: `seal-secret`.

**Env var from a secret missing in the container.** The
`envVarsFrom.secrets[].name` must match the `secrets[].name` entry, and
`mappings` keys are `ENV_VAR: secretKey` — a mapping to a nonexistent
key injects nothing.

## Networking

**Service A (namespace X) can't reach service B (namespace Y).**
Default Cilium policy allows same-namespace and blocks cross-namespace.
Both sides must declare it: A's `allowTo.services: [{namespace: Y,
name: B}]` AND B's `allowFrom.services: [{namespace: X, name: A}]` —
the default egress does not cover other namespaces, so one side alone
is not enough. In-cluster URL is `http://<service>.<namespace>`.

**Egress to an external API fails.** The service is restricting egress:
`egress.enabled: false` closes external egress entirely (the
`toFQDNs`/`toCIDRs` lists are ignored), and `enabled: true` with
`toFQDNs`/`toCIDRs` declared lets only the listed destinations through —
the external target needs a matching entry. Remember `toFQDNs` items
take `pattern` OR `host`, not both.

**LoadBalancer (`expose`) unreachable.** Check `sourceRanges` — your
client IP must be inside one of the CIDRs.

**Blueprint refused: "... not linked to a data centre".** The blueprint
uses `datacenter.egress` or `ingress.from: [datacenter]` in an
environment that has no private link to the organisation's data centre.
Ask the platform team whether this environment can be linked; until it
is, remove those keys.

**Can't reach a database or service in the data centre.** In order:
`datacenter.egress: true` is at the top level of the blueprint (not
inside a service); the service does not restrict its own egress, or its
`egress.toCIDRs` lists the destination; the destination is inside the
ranges the link covers (ask the platform team); and the far side accepts
you — it sees the address of the data centre's tunnel machines, not your
pod's, so its firewall or database grants must allow those. Only
services, cronjobs and jobs have this path; a `dbServers` pod does not.

## Ingress and domains

**Auto hostname 404s.** Is `ingress.enabled: true` on the service? Is
the pod Ready (the gateway only routes to ready endpoints)? Hostname formula
is `<namespace>-<service>.global.<env>.<org>.ingress.sh` — hyphen
between namespace and service, not a dot.

**A path rule (`ingress.paths`) returns 404.** The request reaches the
target service with the path unchanged: `/api/users` arrives as
`/api/users`, not `/users`. The target has to serve under that prefix.
A blueprint whose `paths[].service` names a service that does not exist
in the same blueprint is refused at render, with the name in the message.

**`403` under one path only, or a path that should be restricted is
open.** Look at the `sourceRanges` of that `ingress.paths` entry: it
replaces the service's list for the path. The `sourceRanges` of the
service the path leads to do not count: they guard that service's own
hostnames. The address compared is the caller's public one on the
internet side, and its own one on the data-centre side.

**Internal hostname (`...internal.<env>.<org>.ingress.sh`) does not
answer.** These names resolve to a private address and only work from
inside the data centre; from a laptop or from the internet they time
out, which is expected. From inside: is `datacenter` in the service's
`ingress.from`? Is the pod Ready? If `sourceRanges` is set, it applies
here too and must include the caller's address in the data centre.

**Custom name on the internal entrance (`ingress.internalHosts`): no
cert / wrong cert / 404.** Almost always the second DNS record. Each name
needs `_acme-challenge.<name>` as a CNAME to
`<name>.acme.<env>.<org>.ingress.sh`, in the organisation's own domain;
without it the platform cannot prove it may hold the certificate. The
cluster lists the exact records it expects:
`kubectl get certificate <service>-internal-tls -n <namespace> -o
jsonpath='{.metadata.annotations.platform\.lwsa\.tech/dns-records}'`.
Compare with `dig +short CNAME _acme-challenge.<name>`; `kubectl
describe challenge -n <namespace>` shows what is still pending. All the
names of a service share one certificate, so one name without its record
holds the new certificate of the others; they keep the old one
meanwhile. Until the certificate exists the name answers with a
certificate that does not cover it, and clients report a name mismatch.
Create or fix the record and wait: the platform retries by itself. If
the message is `rateLimited`, the same set of names was issued 5 times
this week (each cluster of the environment asks for its own): wait, or
stop changing the list back and forth. Plain `http://` on a custom name
answers 301 to `https://`: that is by design.

**Blueprint refused: "ingress.internalHosts ..."** The message names the
fix. The three cases: the service is not published to the data centre
(add `datacenter` to `ingress.from`); the name is a wildcard; the name
is under the platform's own domain (`<env>.<org>.ingress.sh`), where the
service already has its generated names.

**Custom domain: no cert / 404 / TLS errors.** Almost always the CNAME —
it must point at the **global** hostname (never a `<cluster>.local.`
name) and must resolve publicly before cert-manager's HTTP-01 challenge
can pass. Diagnose: `kubectl describe certificate <service>-tls -n
<namespace>` and `kubectl describe order -n <namespace>`. Full recipe in
`custom-domain`. Wildcards are unsupported by design.

## Databases

**Sync failed on `Job/<db>-reuse-check`.** The name of a `cnpg` or
`ferretdb` dbServer was used before in this project, and the earlier
database's backups are still in the bucket. A new database under that name
would inherit the old backup history and end up with no valid backup, so
the platform refuses to create it. Nothing of the database was created and
the rest of that sync was not applied. The hook's log has the instructions:

```bash
kubectl logs -n <namespace> job/<db>-reuse-check
```

Fix it in the blueprint and push: give the database a name never used in
this project; the rest of its definition can stay as it is. Only if you
actually want the old database's data back, use a new name *and* point
`restoreFrom.name` at the old one. ArgoCD retries the sync on its own for
about 6 minutes before showing it as failed; either way it takes a new
commit to get past it.

If the log says the path could not be listed, that is a platform-side
failure (credentials or object storage), not your blueprint: sync again and
escalate if it persists. The same applies if the log says the database does
not exist while `kubectl get cluster -n <namespace>` shows it.

**`restoreFrom` restore failed.** The source dbServer must exist *now*,
be the same type, and have backups. Check the operator's CR and events:
`kubectl get <pxc|cluster|psmdb> -n <namespace>` /
`kubectl describe job -n <namespace>`. Test restores in a non-prod env.

**Alert `WithoutBackup`, or a restored database or volume with no backup.**
The usual cause is a `restoreFrom` still in the blueprint: while it is there
the platform makes no backup of that item. Check that the restored data is
right, then remove the `restoreFrom` block, keep the rest of the entry, and
push. A database's backups start with that sync, a volume's at the next
scheduled run. A `cnpg` / `ferretdb` pod restarts once, so choose the
moment if it has a single replica. If the copy was only for a test, remove
the whole entry instead. To confirm on `cnpg` / `ferretdb`:

```bash
kubectl get cluster <db> -n <namespace> \
  -o jsonpath='{.status.conditions[?(@.type=="ContinuousArchiving")].status}'
# Expected: True
```

**dbServer stuck initializing.** `kubectl get events -n <namespace>
--sort-by=.lastTimestamp | tail -20`. Common: PVC pending (storage
capacity), plan too small for the engine (psmdb and rabbitmq require
≥ `micro`).

## Alerts

**Nothing arrives in Slack.** Three conditions, all required, and all
three are the developer's to meet; no operator is involved:

1. The blueprint has `alerting.enabled: true` with
   `alerting.slack.channel`.
2. The channel exists in Slack. The blueprint cannot create it, and the
   name a new project starts with (`#<project>-<env>-alerts`) is only a
   suggestion nobody created.
3. The channel has invited the Platform's alert bot, `K8s Alerts Bot`:
   type `/invite @K8s Alerts Bot` in the channel. It is a bot posting
   with its own token, not a webhook to install.

When 2 or 3 is missing the alerts are lost silently: Slack answers
`channel_not_found` to the platform, the same for a channel that does
not exist and for one the bot cannot see, and the developer sees
nothing anywhere. Fix the channel or invite the bot, and push nothing:
an alert that is still firing is sent again about every five minutes.

## Access

**`kubectl exec` / port-forward → Forbidden.** You're in `users.view`
(or nothing), not `users.debug`. Ask the team to add you to the
blueprint's `users.debug` and push.

**Namespace stuck Terminating (during teardown).** The platform layer
was deleted before the workload layer, and a finalizer (typically a
Percona backup Job) wedged it. Prevention is the ordered teardown in
`project-lifecycle`; the cure is an operator removing the finalizer by
hand.

Note, only for a project that used `ingress.internalHosts`: a
`Challenge` left in `Terminating` holds the namespace the same way
(`kubectl get challenges -n <namespace>`). It comes from a custom name
removed before its `_acme-challenge` record ever existed; the cure is
the same.

## Still stuck?

Grafana logs + `kubectl get events -n <namespace>
--sort-by=.lastTimestamp` answer most of the rest. Escalate to the
platform team with: the app name, the ArgoCD sync status, and the
relevant `describe` output.
