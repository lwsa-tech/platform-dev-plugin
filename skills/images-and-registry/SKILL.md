---
name: images-and-registry
description: >-
  Use this skill when a developer asks how to build and push container
  images for the platform, which registry to push to, what image-pull
  authentication looks like, how the blueprint `image:` field resolves,
  or how to update an image tag in a blueprint and trigger an ArgoCD
  re-sync. Covers the full local-build → push → bump-tag → sync loop.
---

# Images and the Registry

The blueprint's `image:` fields are plain container image references —
the platform doesn't build images for you. You build and push; the
cluster pulls.

## Which registry

Each org has a registry tied to its SCM provider — GitLab orgs use the
integrated registry (e.g. `registry.gitlab.platform.lwsa.tech`), GitHub
orgs use `ghcr.io/<org>`, AzDO orgs use an ACR. The landing zone SPA
does not display a registry URL. The MCP tool `get_cluster_info` may
include an `env.registry` field: that is the SCM provider's integrated
registry, which can differ from the one the cluster pulls from. If you
don't know which registry your org uses, ask an operator.

Public images (Docker Hub, ghcr.io, quay.io, registry.k8s.io, etc.) work
directly — the clusters mirror the common public registries. Both styles
appear in the demo workloads:

```yaml
image: wordpress:php8.3-apache                                # public
image: ghcr.io/wekan/wekan:v8.24                              # public
image: registry.gitlab.platform.lwsa.tech/labs/flask-todo:v0.1.2  # org registry
```

## Push auth

The convention: **the org's SCM token scope also covers its registry** —
there is no separate platform-issued registry credential. Push with your
own SCM identity:

```bash
# GitLab integrated registry
docker login registry.gitlab.platform.lwsa.tech   # user + PAT with write_repository
# GitHub
echo $GH_TOKEN | docker login ghcr.io -u <user> --password-stdin  # PAT with write:packages
```

## Pull auth (you don't manage it)

Counter-intuitive but important: the platform does **not** inject
`imagePullSecrets` into your namespace, and your blueprint/chart must
never reference one. Private-registry credentials are provisioned at the
**node level** (containerd config on every node), so pods pull
transparently. Consequences:

- If a private registry's pulls fail with `unauthorized`, the fix is
  operator-side: the registry's credentials must be added to the org's
  credential set (`registries[]` in the org's secret) — ask an operator;
  there is nothing to fix in your blueprint.
- Don't copy `imagePullSecrets` patterns from generic Kubernetes
  tutorials; they're dead weight here.

## Build → push → bump

Nodes are **amd64 only**. On an ARM Mac, always build for the right
platform:

```bash
docker build --platform linux/amd64 -t <registry>/<path>/my-app:v1.4.0 .
docker push <registry>/<path>/my-app:v1.4.0
```

Then bump the blueprint and push the repo:

```yaml
services:
  - name: api
    image: <registry>/<path>/my-app:v1.4.0   # was v1.3.2
```

ArgoCD picks up the commit (within ~3 min, or force it:
`argocd app get argocd/<repo>-blueprint --grpc-web --hard-refresh`); the
sync updates the Deployment, which rolls the pods onto the new image.

## Tag discipline

Use immutable tags (`v1.4.0`, `2026-07-16-abc123`). Avoid `latest` (and
tagless references) in blueprints:

- GitOps can't see a re-pushed `latest` — the manifest didn't change, so
  nothing re-syncs and running pods keep the old image until they happen
  to restart.
- You lose the audit trail: the git history no longer tells you what was
  actually running.

If you're stuck with a mutable tag temporarily, force a rollout with
`kubectl rollout restart deploy/<service> -n <namespace>` (requires
`users.debug`) — but treat that as a smell, not a workflow.

## Common failures

| Symptom | Cause | Fix |
|---|---|---|
| `ImagePullBackOff` / `manifest unknown` | Tag never pushed, or typo in the reference | `docker manifest inspect <ref>` locally; fix and re-push |
| `unauthorized` on a private image | Registry creds not in the org's node-level credential set | Ask an operator to add the registry to the org's `registries[]` |
| `exec format error` in the container log, or `no match for platform` at pull | arm64-only image | Rebuild with `--platform linux/amd64` |
| New tag pushed but pods unchanged | Blueprint still pins the old tag, or you re-pushed a mutable tag | Bump `image:` in the blueprint; prefer immutable tags |

## See also

- `convention-cheatsheet` §10 — registry conventions summary.
- `troubleshoot` — the full symptom → fix catalogue.
