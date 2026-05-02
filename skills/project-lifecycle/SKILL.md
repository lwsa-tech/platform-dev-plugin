---
name: project-lifecycle
description: >-
  Use this skill when a developer asks to delete a project, rename it,
  transfer it to another org, archive it, or asks "what happens to the
  data when I delete the repo?". The platform's lifecycle model is
  deliberately minimal — create via the landing zone, edit via push,
  delete via SCM-repo deletion. No rename, no transfer.
---

# Project Lifecycle

Stub — content pending.

## Outline

- **Create.** Landing zone → New Project, or `create-project` skill, or
  POST `/api/orgs/{org}/projects`. Seeds the starter (README,
  `.gitignore`, `<env>/blueprint.yaml`, `<env>/helm/`).
- **Update.** Edit `<env>/blueprint.yaml`, push. ArgoCD picks the change
  up automatically; explicit refresh / sync if you don't want to wait.
- **Delete.** Delete the SCM repo. The project's ApplicationSet entry
  disappears; ArgoCD prunes the Namespace, AppProject, all RoleBindings,
  Secrets, PVCs (yes — including data-bearing PVCs), and any DB-server
  CRs. There is no undelete. **Back up anything you care about first.**
- **No rename.** The project name is the Namespace name and the
  AppProject name; renaming would break the ApplicationSet generator's
  identity tracking and orphan in-flight resources. If you really need a
  new name, create a fresh project, copy `<env>/blueprint.yaml` (with
  the new name), point apps at the new namespace, then delete the old
  repo.
- **No transfer.** Cross-org transfer is unsupported — the SCM token
  scope, the AppProject mapping, and the registry scope all assume the
  project lives in its original org's GitOps host.
- **Archiving.** No first-class archive. The closest thing: empty out
  the blueprint (no `services`, no `dbServers`, etc.) so ArgoCD prunes
  workloads but leaves the AppProject in place — useful as a parking
  state before full delete.

## Per-provider delete commands

- GitHub: `gh repo delete <org>/<name> --yes`
- GitLab: `glab repo delete <group>/<name> --yes`
- AzDO: `az repos delete --name <name> --org <org> --project <project>`
