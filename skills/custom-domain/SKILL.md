---
name: custom-domain
description: >-
  Use this skill when a developer asks to "use my own domain", "point a
  custom hostname at my service", "set up a vanity URL", "CNAME my
  domain", or asks about Let's Encrypt / cert-manager / TLS for a
  service ingress. The platform handles cert provisioning automatically;
  the only manual step is the DNS CNAME, which must point at the
  service's failover-aware global hostname
  (`{namespace}-{service}.global.{env}.{org}.ingress.sh`).
---

# Custom Domain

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
IP-restricted — it applies to all hosts on the Ingress.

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

## See also

- `convention-cheatsheet` §6 — hostname formulas.
- `troubleshoot` — "custom domain returns 404 / no cert".
