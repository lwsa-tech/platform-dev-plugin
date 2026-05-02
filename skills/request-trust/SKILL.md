---
name: request-trust
description: >-
  Use this skill when a developer needs cluster-scoped resources or a
  privileged Pod Security Standard for their project — operators, CRDs,
  ClusterRoles, host-level access. By default every project is namespace-
  scoped with PSS `restricted`; trust is granted explicitly by adding the
  project to the cluster's `trusted_projects` set. This skill explains
  what trust unlocks and the operator runbook to request it.
---

# Request Trust

Stub — content pending.

## Outline

- **Default project shape.** AppProject `clusterResourceWhitelist: []`,
  PSS label `restricted`, namespace-scoped only. Workloads run with
  non-root, no-privileged, dropped capabilities.
- **What trust unlocks.**
  - PSS label flips to `privileged` on the project namespace —
    privileged containers, hostPath, hostNetwork, hostPID become
    allowed.
  - `clusterResourceWhitelist: [*/*]` — the project's `<env>/helm/` can
    template any cluster-scoped resource, including CRDs and
    ClusterRoles.
- **How to ask.** Operators add your project to the relevant cluster's
  `trusted_projects` set in `~/platform-infra/<org>/clusters.tf` and
  re-apply. There's no self-service path — trust is a deliberate
  operator decision.
- **What to include in the ask.** A concrete reason (e.g. "I need to
  install the FOO operator's CRDs"); whether the trust is per-env or
  cluster-wide; how long you need it (some asks are one-off and can be
  revoked once a CRD is installed).
- **Test verification.** The platform's
  `~/platform-modules/.claude/skills/trusted-testing/` skill exercises
  the per-cluster trust state — operators run it after rollout.
