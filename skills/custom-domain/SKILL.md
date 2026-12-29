---
name: custom-domain
description: >-
  Use this skill when a developer asks to "use my own domain", "point a
  custom hostname at my service", "set up a vanity URL", "CNAME my
  domain", or asks about Let's Encrypt / cert-manager / TLS for a
  service ingress. The platform handles cert provisioning automatically;
  the only manual step is the DNS CNAME, which must point at the
  service's failover-aware global hostname
  (`{namespace}-{service}.global.{env}.{org}.ingress.sh`). Also covers a
  custom name for a service published to the organisation's data centre
  (`ingress.internalHosts`), which takes two DNS records instead of one.
---

# Custom Domain

This page is about a service published **on the internet**, the usual
case. For a service published to the organisation's data centre
(`ingress.from: [datacenter]`), go to
[On the internal entrance](#on-the-internal-entrance-data-centre) below:
the field and the DNS records are different.

Two steps, in either order — nothing happens until both are true:

1. **DNS**: CNAME your domain to the service's **global** hostname.
2. **Blueprint**: add the domain to `services[].ingress.hosts`.

## 1. The CNAME

Every ingress-enabled service gets two auto-hostnames:

- `<namespace>-<service>.global.<env>.<org>.ingress.sh` — **failover
  anchor**; always points at the org's *active* cluster. **CNAME here.**
- `<namespace>-<service>.<cluster>.local.<env>.<org>.ingress.sh` —
  pinned to one cluster. **Never CNAME here** — when the platform fails
  over to another cluster, the global name follows automatically and the
  cluster-local name doesn't.

Real example (from the platform's own test suite):

```
echo3.giba.tech.  CNAME  hello-echo3.global.staging.develop.ingress.sh.
```

(namespace `hello`, service `echo3`, env `staging`, org `develop`.)

Apex domains (`example.com` itself) can't carry a true CNAME — use your
DNS provider's ALIAS/ANAME/flattening feature, or put the app on
`www.example.com`.

## 2. The blueprint

```yaml
services:
  - name: wp
    image: wordpress:php8.3-apache
    plan: small
    port: 80
    ingress:
      enabled: true
      hosts:
        - www.example.com
        - example.com          # list every hostname you CNAME'd
```

The auto-generated hostnames stay active alongside your custom ones.
`ingress.sourceRanges` (CIDR list) is available if the service must be
IP-restricted — it applies to all hosts on the Ingress. To restrict one
path only, put `sourceRanges` on its `ingress.paths` entry (`path-routing`
skill); it also covers every host.

## Certificates — automatic, but chain-dependent

cert-manager issues one Let's Encrypt certificate covering all entries
in `hosts` (SAN cert, stored as Secret `<service>-tls`), using an
**HTTP-01** challenge. That means:

- The cert can only be minted **after** your CNAME resolves to the
  active cluster — Let's Encrypt must reach
  `http://www.example.com/.well-known/acme-challenge/...` through the
  platform's ingress. DNS first, then patience: allow DNS TTL +
  ~30–60s for the ACME order after the first request.
- Wildcard hosts (`*.example.com`) are **not supported** — HTTP-01
  can't validate wildcards. List hostnames explicitly, or terminate the
  wildcard outside the platform.
- Standby / recovery clusters deliberately mint nothing (the challenge
  wouldn't reach them). Certs re-issue automatically on the cluster
  that becomes active.

## Verify

```bash
# 1. DNS chain: custom → global → cluster → LB IP
dig +short www.example.com          # should show the global CNAME, then an IP
# 2. Cert status (users.view suffices)
kubectl get certificate -n <namespace>
kubectl describe certificate <service>-tls -n <namespace>   # Ready=True?
# 3. End to end
curl -sv https://www.example.com -o /dev/null 2>&1 | grep -E 'subject|issuer'
```

If the Certificate hangs in `Ready=False`, `kubectl describe order -n
<namespace>` shows the pending HTTP-01 challenge — almost always the
CNAME isn't resolving yet or points at a cluster-local name.

## Removing a domain

Delete the entry from `hosts`, push, then prune the Ingress change:
the platform syncs without prune by default. From the project repo, confirm
ArgoCD has compared against the pushed removal before pruning:

```bash
EXPECTED_REVISION="$(git rev-parse HEAD)"
argocd app get argocd/<repo>-blueprint --hard-refresh --grpc-web -o json \
  | jq -e --arg revision "$EXPECTED_REVISION" \
      '.status.sync.revisions | index($revision) != null' >/dev/null
argocd app sync argocd/<repo>-blueprint --prune --grpc-web
```

Then verify the old hostname is absent from the HTTPRoute and, when all custom
hosts were removed, that the service Certificate is `NotFound`. Do not accept
the sync exit code or `Synced/Healthy` alone as proof of deletion. Keep the DNS
record until the app stops serving the hostname. Repeat on every cluster that
consumes the shared blueprint.

## On the internal entrance (data centre)

Only in an environment linked to the organisation's data centre, for a
service that lists `datacenter` in `ingress.from`. The custom name is
typically the one callers inside the data centre already use for the
app, so nothing changes for them when the app moves to the platform.

### 1. The blueprint

```yaml
services:
  - name: api
    image: registry.example.com/billing/api:1.4.2
    plan: small
    port: 8080
    ingress:
      enabled: true
      from: [datacenter]
      internalHosts:
        - app.corp.example.com
```

Not `hosts`: that list is the internet side. Exact names only; a
wildcard, or a name under the platform's own `<env>.<org>.ingress.sh`,
is refused when the blueprint renders.

### 2. Two DNS records per name

In the organisation's own domain, created by whoever runs it. Once per
name; neither changes afterwards.

```
app.corp.example.com.                  CNAME  <namespace>-api.internal.<env>.<org>.ingress.sh.
_acme-challenge.app.corp.example.com.  CNAME  app.corp.example.com.acme.<env>.<org>.ingress.sh.
```

- The first sends callers to the environment's active cluster. Point it
  at the `internal.<env>` name, never at a
  `<cluster>.internal.<env>` one, so it follows a failover.
- The second lets the platform prove to Let's Encrypt that it may hold a
  certificate for the name. Its target is the name itself followed by
  `.acme.<env>.<org>.ingress.sh`.

The cluster prints the exact records it expects, for every name of the
service:

```bash
kubectl get certificate <service>-internal-tls -n <namespace> \
  -o jsonpath='{.metadata.annotations.platform\.lwsa\.tech/dns-records}'
```

### What you get

- HTTPS on the custom name, with a Let's Encrypt certificate the
  platform obtains and renews by **DNS validation**. Nothing has to be
  reachable from the internet, and the name can resolve to a private
  address. Allow about two minutes after both the blueprint and the
  records exist.
- The same `paths` and `sourceRanges` as the service's generated names.
- On port 80 the custom name answers with a redirect to HTTPS. A caller
  that cannot follow it has the generated name, which also answers plain
  HTTP.
- The name is served on every linked cluster of the environment, standby
  included, so a failover needs no new certificate.
- One certificate (Secret `<service>-internal-tls`) covers all the names
  of the service. A name added without its `_acme-challenge` record
  holds the new certificate back; the names that already worked keep the
  old one meanwhile.
- Every change to the list of names is a new certificate, on each linked
  cluster. Let's Encrypt issues at most 5 a week for the same exact set
  of names, so do not flip a list back and forth: with two clusters the
  third round in a week is refused.
- The name appears in the public certificate transparency logs, as with
  any publicly trusted certificate.

### Verify

From a machine inside the data centre (the name resolves to a private
address; from a laptop it times out):

```bash
dig +short CNAME _acme-challenge.app.corp.example.com   # the .acme. target
kubectl get certificate <service>-internal-tls -n <namespace>   # Ready=True?
curl -sv https://app.corp.example.com -o /dev/null 2>&1 | grep -E 'subject|issuer'
```

If the Certificate stays `Ready=False`: `kubectl describe challenge -n
<namespace>`. Almost always the `_acme-challenge` record is missing, or
points somewhere else. Create or fix the record and wait: the platform
retries by itself. Until the certificate exists the name answers with a
certificate that does not cover it (the platform's own, or the service's
previous one), so clients report a name mismatch.

### Removing a name

Delete the entry from `internalHosts` and push. The certificate is
reissued without the name and the name stops answering; when the last
name goes, prune as in "Removing a domain" above (the Certificate and the
Gateway `<service>-internal` are the resources to see gone). Remove the
two DNS records afterwards.

Note, only for a name whose `_acme-challenge` record never existed:
removing it from the blueprint leaves a `Challenge` object in
`Terminating` (`kubectl get challenges -n <namespace>`), which also
holds a later deletion of the project. Ask the platform team to clear
it; or create the record first, let the certificate issue, and remove
the name afterwards.

## See also

- `convention-cheatsheet` §6 — hostname formulas.
- `troubleshoot` — "custom domain returns 404 / no cert".
