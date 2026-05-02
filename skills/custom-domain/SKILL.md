---
name: custom-domain
description: >-
  Use this skill when a developer asks to "use my own domain", "point a
  custom hostname at my service", "set up a vanity URL", "CNAME my
  domain", or asks about Let's Encrypt / cert-manager / TLS for a
  service ingress. The platform handles cert provisioning automatically;
  the only manual step is the DNS CNAME, which must point at the
  active-cluster failover anchor (`*.global.<env>.<org>.ingress.sh`).
---

# Custom Domain

Stub — content pending.

## Outline

- **Always CNAME to the active-cluster failover anchor.**
  ```
  www.example.com  CNAME  <service>.<namespace>.global.<env>.<org>.ingress.sh
  ```
  Example: `www.giba.tech CNAME wp.portal.global.prod.demo.ingress.sh`.
- **Never CNAME to a cluster-specific name.** The platform fails over
  between clusters within an org by re-pointing the `*.global.<env>.<org>.ingress.sh`
  wildcard; cluster-local names move with their cluster.
- **Add the host to `services[].ingress.hosts`** in the blueprint:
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
  ```
- **cert-manager mints a Let's Encrypt cert via HTTP-01** as soon as the
  CNAME chain resolves. First request after rollout may take ~30s while
  the order completes.
- **Standby / recovery clusters mint nothing.** Custom-domain validation
  only happens against the active cluster.
- **Multiple hostnames** — list them all under `hosts:`. cert-manager
  issues a SAN cert covering all of them.
- **Wildcards** — not supported in v1 (HTTP-01 doesn't do wildcards).
  Use DNS-01 outside the platform if you need a wildcard.

## Sources

- Failover anchor wildcard: `~/platform-modules/common/main.tf:40-47`
- Ingress template: `~/platform-charts/charts/render/templates/_service.yaml`
