---
name: db-shell
description: >-
  Use this skill when a developer asks to "open a shell on my database",
  "run a SQL query", "connect to the postgres / mysql / mongo / redis",
  "psql into prod", or "I need to inspect data". The primary path is `exec`
  into a workload pod via k9s or `kubectl exec` and use the auto-injected
  DB env vars to launch the matching client. No port-forward stunt — the
  `users.debug` RoleBinding already grants `pods/exec`.
---

# Open a DB Shell

Stub — content pending.

## Outline

- **Prerequisite.** Your email must appear in the project's
  `users.debug` list. See `convention-cheatsheet` §8 for what that
  unlocks (`pods/exec`, ArgoCD `debug` role).
- **k9s path** (recommended).
  ```
  k9s --context <cluster> -n <project-namespace>
  ```
  Pick a workload pod (any container with the auto-injected env vars
  works). Press `s` to shell in.
- **kubectl path** (scripted).
  ```
  kubectl exec -n <ns> -it <pod> -- /bin/sh
  ```
- **Auto-injected env vars** — exhaustive list in `convention-cheatsheet`
  §3. Key ones:
  - PXC / CNPG: `psql "$DATABASE_URL"` or `mysql -h $DB_HOST -u $DB_USER -p"$DB_PASSWORD" $DB_NAME`.
  - PSMDB / FerretDB: `mongosh "$MONGODB_URI"`.
  - Dragonfly: `redis-cli -h $REDIS_HOST -a "$REDIS_PASSWORD"`.
- **If the workload image lacks the client binary**, drop to a
  short-lived debug pod inside the same namespace:
  ```
  kubectl run -n <ns> -it --rm debug \
    --image=postgres:16 --restart=Never -- bash
  # then use the same env vars; cluster DNS resolves the same hostnames.
  ```
- **Don't port-forward.** It bypasses CiliumNetworkPolicies but breaks
  audit, and writeable connections from a laptop are how prod data
  disappears.

## Sources

- DB env-var injection: `~/platform-charts/charts/render/templates/_podtemplatespec.yaml`
- Debug RoleBinding: `~/platform-charts/charts/platform-project/templates/rbac.yaml`
