---
name: create-project
description: >-
  Use this skill when a developer asks to create a new GitOps project repo
  on the platform — "scaffold a new project", "bootstrap a repo", "I need a
  new app on env X", or similar. The path depends on the org's SCM
  provider: GitLab orgs are auto-created server-side via the landing zone
  (the requester is added as a project-level Maintainer without joining the
  group, preserving project isolation). GitHub and Azure DevOps orgs are
  created by the developer with `gh` / `az` so the requester owns the repo
  from the start — the landing zone gives the exact commands but does not
  call the SCM API on those providers.
---

# Create a Project

A platform project is one Git repo with one or more `<env>/blueprint.yaml`
files. The repo lives on the org's SCM (GitHub / GitLab / Azure DevOps);
ArgoCD's ApplicationSet generator polls the org and discovers the new
repo within ~3 minutes of the first push.

## Required inputs (any provider)

- **Organization slug** — `develop`, `demo`, `platform-lwsa`, etc. The
  landing zone's "Sua organização" chapter lists every org you can target
  and which SCM provider it uses.
- **Project name** — must satisfy Kubernetes namespace rules: lowercase
  alphanumerics + hyphens, 3..63 chars, starts with a letter, doesn't end
  with a hyphen. The name becomes the Namespace, the AppProject, *and* the
  SCM repo.
- **Envs** — list of envs you want a starter for, e.g. `["dev"]` or
  `["staging","prod"]`. Each env gets its own `<env>/` subtree.

## How creation works per provider

The landing zone splits behaviour by provider on purpose:

| Provider | Auto-created? | Why |
|---|---|---|
| **GitLab** | Yes — server-side via the landing zone | Adding a developer to a group inherits everywhere, breaking isolation. The landing zone uses `POST /projects/:id/invitations` to add the requester as a **project-level** Maintainer only. |
| **GitHub** | No — you run `gh repo create` yourself | Free-tier GitHub orgs don't expose OIDC-email → username mapping, so the landing zone can't reliably grant the requester per-repo admin after creating it under the org token. Easier and safer for you to create + own the repo from your own `gh`. |
| **Azure DevOps** | No — you run `az repos create` yourself | AzDO uses project-group permissions, not per-repo collaborators. Same reasoning as GitHub: simpler to create from your own credentials. |

## GitLab path: server-side via the landing zone

Use the landing zone's "Criar um projeto" chapter, or call the endpoint
directly:

```
POST https://landing-zone.platform.lwsa.tech/api/orgs/{org}/projects
Authorization: Bearer <oauth-token>     # or browser session
Content-Type: application/json

{
  "name": "my-app",
  "envs": ["dev"],
  "starter": "basic"
}
```

Response on 200:

```json
{
  "cloneUrl": "git@gitlab.com:<group>/my-app.git",
  "browseUrl": "https://gitlab.com/<group>/my-app",
  "blueprintPath": "dev/blueprint.yaml",
  "nextSteps": [
    "git clone git@gitlab.com:<group>/my-app.git",
    "cd my-app",
    "Edit dev/blueprint.yaml — add your services and dbServers.",
    "git push",
    "ArgoCD will discover the repo within ~3 minutes."
  ]
}
```

The endpoint:

- Validates the name (400 on schema error).
- Reads the org's elevated SCM token from the `landing-zone-scm-tokens` Secret.
  Missing or under-scoped → 503 with an explicit message; escalate to
  operators rather than retrying.
- Creates the project under the group, seeds the starter (README,
  `.gitignore`, `<env>/blueprint.yaml`, `<env>/helm/`) in one atomic
  commit, and adds the requester as a project-level Maintainer.

If the org's provider isn't GitLab, the same endpoint returns **501** with
a payload pointing back at this skill — no auto-create.

## GitHub path: create the repo yourself

The landing zone's "Criar um projeto" chapter gives you copy-pasteable
commands tailored to the org. Equivalent CLI:

```
gh repo create <org>/<name> --private --add-readme
git clone git@github.com:<org>/<name>.git
cd <name>
# create dev/blueprint.yaml — see the seed template below
git add . && git commit -m "seed blueprint" && git push
```

Or via the web UI: `https://github.com/organizations/<org>/repositories/new`.

## Azure DevOps path: create the repo yourself

```
az repos create --name <name> \
  --org https://dev.azure.com/<org> \
  --project <team-project>
git clone git@ssh.dev.azure.com:v3/<org>/<team-project>/<name>
cd <name>
# create dev/blueprint.yaml — see the seed template below
git add . && git commit -m "seed blueprint" && git push -u origin main
```

Or via the web UI: `https://dev.azure.com/<org>/<team-project>/_git`.

## Seed template (GitHub / Azure DevOps)

For the GitLab path, this is done for you. For GitHub / AzDO, create
`<env>/blueprint.yaml` with at minimum:

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/lwsa-tech/platform-static/main/schemas/blueprint.json
users:
  view: []
  debug:
    - <your email>

alerting:
  enabled: true
  slack:
    # A suggested name: nobody has created this channel. It has to exist in
    # Slack and has to have invited the Platform's alert bot (type
    # `/invite @K8s Alerts Bot` in the channel). Until then this project's
    # alerts are lost without any error. Or put here a channel that already
    # has the bot.
    channel: "#<project-name>-<env>-alerts"

# add services / dbServers below — see the author-blueprint skill
```

The alert channel is the developer's to set up: create it in Slack and type
`/invite @K8s Alerts Bot` in it, or name a channel that already has the bot;
until then the project's alerts are lost silently (`convention-cheatsheet` §9).

The namespace and AppProject take their name from the **repo name** — the
blueprint has no `name` field.

Useful references:

- Live JSON schema:
  `https://raw.githubusercontent.com/lwsa-tech/platform-static/main/schemas/blueprint.json`
- Worked examples: `dev/blueprints/` in the public
  `https://github.com/lwsa-tech/platform-demo-workloads` repo
- What the blueprint expands to: the render chart lives in the
  platform-internal `platform-charts` repo (not accessible to
  developers) — the `convention-cheatsheet` skill mirrors its behavior

## After the repo exists (any provider)

ArgoCD's ApplicationSet generator polls the org every few minutes. To
force discovery:

```
argocd appset get <appset> --grpc-web --hard-refresh
```

…or click "Refresh" on the AppSet in the ArgoCD UI.

The first sync creates the Namespace + AppProject + RoleBindings. After
that, each push to the default branch triggers a re-sync.

## Things to avoid

- **Do not** add yourself to the GitLab *group* — even read access on the
  group cascades to every project and breaks isolation. The landing zone
  adds you as a *project*-level Maintainer only; do the same if you ever
  need to grant access manually.
- **Do not** rename the repo after creation — see the `project-lifecycle`
  skill. Delete + recreate if you really need a new name.
- **Do not** copy a blueprint from another project verbatim without
  changing the `name` field; the name drives the namespace and AppProject.
