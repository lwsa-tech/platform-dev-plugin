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

Stub — content pending.

## Outline

- **Per-org registry URL.** Surfaced on the landing zone's Pointers page
  (`registry.url` per env). GitLab orgs use the integrated container
  registry at `<group>.platform.lwsa.tech:5050`; GitHub orgs use
  `ghcr.io/<org>`; AzDO orgs use the project ACR. The platform tooling
  assumes the registry's auth scope matches the SCM org/group name.
- **Push auth.** Same elevated SCM token used for repo creation also
  authenticates registry pushes — no separate registry credential. See
  `~/platform-modules/common/scm.tf:13-29` for the scopes.
- **Build → push.** Standard `docker build` / `podman build` + `docker
  push`. Tag discipline: prefer immutable tags (`v1.2.3`,
  `2026-04-30-abc123`); avoid `latest` in blueprints because ArgoCD has
  no way to detect a re-pushed `latest` and won't re-sync.
- **Bump in blueprint.** Edit `services[].image` (or `cronjobs[].image`,
  `jobs[].image`, `dbServers[].image` for custom CR images), commit,
  push. ArgoCD picks the change up; the next sync recreates the
  Deployment with the new image, which forces a pod restart.
- **Image-pull-secret pattern.** Auto-injected into the project namespace
  by the platform when the registry requires auth. The dev never
  references `imagePullSecrets` directly in their blueprint or chart.
- **Multi-arch.** The platform's nodes are amd64 today. Pushing
  arm64-only images will fail the pull at scheduling time.

## Sources

- Per-env registry URL field: `~/platform-modules/cockpit/cockpit.tf` `local.config_transformed`
- SCM token scopes: `~/platform-modules/common/scm.tf:13-29`
