---
name: author-blueprint
description: >-
  Use this skill when a developer asks how to write or extend a
  blueprint.yaml — adding services, dbServers, secrets, cronjobs, jobs,
  volumes, users, slack, or autoscaling — or asks what a specific blueprint
  field does. Walks every top-level section against the JSON Schema
  (~/platform-static/schemas/blueprint.json) with worked examples taken
  from the demo workloads (portal, kanban, nextcloud, broker, utilities).
---

# Author a Blueprint

Stub — content pending. The convention layer (defaults, env vars, plans,
RBAC) is documented in the `convention-cheatsheet` skill. This skill
fleshes out the per-section authoring guide.

## Outline

- `name`, `users.view`, `users.debug`, `slack.channel` — the always-on
  required-ish fields.
- `services[]` — `image`, `plan`, `port`, `replicas`, `ingress`,
  `expose`, `additionalPorts`, `mountVolumes`, `envVarsFrom`,
  `allowFrom`, `allowTo`, `egress`, `autoscaling`, `pathsExist`,
  `autoInstrumentation`.
- `dbServers[]` — types (`pxc`, `cnpg`, `psmdb`, `ferretdb`, `dragonfly`,
  `rabbitmq`), `version`, `plan`, `size`, `replicas`, `expose`,
  `restoreFrom`, operator-specific knobs.
- `secrets[]` — sealed-secret-backed Secrets; defer to `seal-secret`
  skill for the sealing workflow.
- `cronjobs[]`, `jobs[]` — same env-var injection as services; schedule
  syntax; concurrency policy.
- `volumes[]` — `size`, `class` (default gp3), `ownership`,
  `accessMode` (RWO is the only option for now).

## Sources

- Schema: `~/platform-static/schemas/blueprint.json`
- Worked examples: `~/platform-demo-workloads/staging/blueprints/{portal,kanban,nextcloud,broker,utilities,bench,agent,hello}/blueprint.yaml`
- Render templates: `~/platform-charts/charts/render/templates/`
