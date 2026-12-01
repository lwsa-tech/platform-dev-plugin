---
name: dev-onboarding
description: >-
  Use this skill when a developer asks how to get set up to work on the
  platform — installing CLI tools (devbox, kubelogin, kubeseal, k9s, gh /
  glab / az), authenticating to Keycloak, getting a kubeconfig, finding the
  ArgoCD UI, cloning their project repo, or running their first blueprint
  commit through to a healthy ArgoCD sync. Trimmed to the dev path; the
  operator pre-flight (terragrunt, AWS, VPN, devbox shell from
  `platform-infra`) is out of scope here.
---

# Developer Onboarding

The dev-facing path. You will not need `terragrunt`, AWS credentials, or
access to `platform-modules` — those are operator-only.

## 1. Install the CLI tools

The platform standardises on these:

| Tool | Why | Install |
|---|---|---|
| `kubectl` | Talk to clusters | `brew install kubectl` (or asdf/mise) |
| `kubelogin` (oidc-login) | OIDC auth plugin for kubectl | `brew install int128/kubelogin/kubelogin` |
| `kubeseal` | Optional CLI fallback for sealing | `brew install kubeseal` |
| `k9s` | Cluster TUI; primary path for `db-shell` | `brew install k9s` |
| `argocd` | CLI for ArgoCD (refresh / sync without leaving the terminal) | `brew install argocd` |
| `gh` / `glab` / `az` | Whichever your org's SCM uses | `brew install gh` etc. |

Optional: `devbox` if you want a reproducible shell with all of the above
pinned. The platform itself uses devbox; you don't have to.

## 2. Authenticate

Two surfaces matter:

### Landing zone (browser)
Open `https://landing-zone.platform.lwsa.tech`. Keycloak login. Your
business unit's email-domain allowlist is enforced server-side — if you see
a 403, your account isn't in the configured BU domains and you need an
operator to update the allowlist.

### kubectl (terminal)
The landing zone's "Sua organização" chapter shows a kubeconfig per cluster
(public-key material only — safe to copy). Save it to
`~/.kube/configs/<cluster>` and add to your `KUBECONFIG`:

```
export KUBECONFIG=$HOME/.kube/configs/<cluster>:$KUBECONFIG
kubectl config use-context <cluster>
kubectl auth whoami
```

The first `kubectl` call triggers `kubelogin` to open a browser window for
the OIDC flow. After login, `Username` should be `oidc:<your.email>`.

## 3. Find your project's pointers

Landing zone → "Sua organização". Pick the org; the page is env → cluster.

Per env:

- **SCM (GitOps)** — the provider and org where your project repo lives.
- **Slack channel** for alerts, and the env's hosted zone.
- **Admins / Monitors** — the platform-level users of that env.
- **Sealed Secrets cert** — copy / download for offline `kubeseal`, or use
  the "Selar segredos" chapter, which seals server-side.

Per cluster:

- **Condition** — active, standby or recovery.
- **ArgoCD link.** Sync your app, view its tree.
- **Grafana link.** Drill into your namespace's metrics + logs.
- **Kubeconfig** — copy / download.

## 4. Create your first project

Two paths:

- **Landing zone → New Project** — pick name, env(s), starter. Returns the
  clone URL, the blueprint path, and a "Next steps" checklist.
- **`create-project` skill** (this plugin) — same call from your shell /
  Claude session.

The starter seeds:

- `README.md`
- `.gitignore`
- `<env>/blueprint.yaml` with `users.debug: [<your email>]`, an
  `alerting.slack.channel`, and a `$schema` pointer to the blueprint
  JSON schema.
- `<env>/helm/` skeleton (empty `Chart.yaml`, `values.yaml`,
  `templates/`).

## 5. Make your first change

```
git clone <your-clone-url>
cd <your-repo>
$EDITOR <env>/blueprint.yaml
```

Add a service. The minimum viable service:

```yaml
services:
  - name: web
    image: nginx:1.27
    plan: pico
    port: 80
    ingress:
      enabled: true
```

Push. ArgoCD's ApplicationSet picks the new repo up within a minute or
two; if you don't want to wait, hit "Refresh" on the AppSet in ArgoCD.

```
git add <env>/blueprint.yaml
git commit -m "first service"
git push
```

## 6. Watch it land

ArgoCD UI:
- Find your namespace under Applications.
- Click → tree view → confirm Deployment, Service, Ingress, NetworkPolicy
  are all `Synced` + `Healthy`.

Hostname:
- Default: `https://<your-namespace>-web.global.<env>.<org>.ingress.sh`
  (namespace and service joined by a hyphen).
- Cert is provisioned by Let's Encrypt automatically; first request may
  take ~30s while the order completes.

## 7. Where to look next

- **`author-blueprint` skill** — every top-level blueprint key, with
  worked examples from the demo workloads.
- **`convention-cheatsheet` skill** — plans, env vars, network policy
  defaults, ingress formula, RBAC, backups.
- **`seal-secret` skill** — sealing values, embedding in `secrets:`,
  consuming via `envVarsFrom.secrets`.
- **`db-shell` skill** — opening a shell on your pod and connecting to
  the auto-provisioned database.
- **`custom-domain` skill** — CNAME pattern for bringing your own
  hostname.
- **`troubleshoot` skill** — common pitfalls (RWO + replicas, sealed
  secret namespace mismatch, CNAME pointing at the wrong cluster, etc.).
