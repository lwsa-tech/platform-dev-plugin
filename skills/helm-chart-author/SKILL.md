---
name: helm-chart-author
description: >-
  Use this skill when a developer asks how to drop raw Kubernetes resources
  into their project alongside the blueprint — CRD instances, Jobs that the
  blueprint can't express, ConfigMaps with arbitrary keys, ServiceMonitors,
  custom Roles. The platform supports a `<env>/helm/` skeleton seeded into
  every project repo for exactly this.
---

# Author the project's helm/ chart

Stub — content pending.

## Outline

- When to reach for `<env>/helm/` instead of pushing to the blueprint:
  CRD instances (KEDA ScaledObject already handled by blueprint
  `autoscaling`, but operators emit other CRs), VPA, custom
  ServiceMonitors, raw Jobs with templated args, ConfigMaps with binary
  data.
- What's allowed by default: namespace-scoped resources only. AppProject
  enforces this — see `~/platform-charts/charts/platform-project/templates/appproject.yaml`.
- What requires trust: cluster-scoped resources. Trust is granted only to
  projects in the cluster's `trusted_projects` set. See `request-trust`
  skill.
- Layout: `<env>/helm/Chart.yaml` + `<env>/helm/values.yaml` +
  `<env>/helm/templates/`. The render chart wraps it as a sub-chart.
- Naming: every resource must scope to the project namespace; no
  cross-namespace references.

## Sources

- AppProject template: `~/platform-charts/charts/platform-project/templates/appproject.yaml`
- Render chart entry: `~/platform-charts/charts/render/templates/default.yaml`
