---
name: create-project
description: >-
  Use this skill when a developer asks to create a new GitOps project repo
  on the platform — "scaffold a new project", "bootstrap a repo", "I need a
  new app on env X", or similar. The skill drives the landing zone's
  POST /api/orgs/{org}/projects endpoint (or the equivalent MCP tool) to
  create the SCM repo, seed the starter (README, .gitignore,
  <env>/blueprint.yaml, <env>/helm/), and return clone-url plus next steps.
  Falls back to direct provider-API instructions when the landing zone is
  unreachable.
---

# Create a Project

A platform project is one Git repo with one or more `<env>/blueprint.yaml`
files. Creating it sets up the SCM repo on the org's GitOps host (GitHub
org / GitLab group / Azure DevOps team project) and seeds the starter so
you can push immediately.

## Inputs

Required:

- **Organization slug** — `develop`, `demo`, `platform-lwsa`, etc. The
  Pointers page on the landing zone lists every org you can target.
- **Project name** — must satisfy Kubernetes namespace rules: lowercase
  alphanumerics + hyphens, ≤63 chars, starts/ends with alphanumeric. The
  same name becomes the Namespace, the AppProject, and the SCM repo.
- **Envs** — list of envs you want a starter for, e.g. `["dev"]` or
  `["staging","prod"]`. Each env gets its own `<env>/` subtree in the repo.

Optional:

- **Starter** — defaults to `basic`. Other starters can be added by the
  platform team in `~/platform-landing-zone/internal/scm/starters/`.

## Primary path: the landing zone API

```
POST https://landing-zone.platform.lwsa.tech/api/orgs/{org}/projects
Authorization: Bearer <oauth-token>     # or browser session via /oauth/...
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
  "provider": "github",
  "name": "my-app",
  "cloneUrl": "git@github.com:<org>/my-app.git",
  "browseUrl": "https://github.com/<org>/my-app",
  "blueprintPath": "dev/blueprint.yaml",
  "nextSteps": [
    "git clone git@github.com:<org>/my-app.git",
    "edit dev/blueprint.yaml",
    "git push to trigger ArgoCD",
    "...etc"
  ]
}
```

The endpoint:

- Validates the name (400 on schema error).
- Reads the org's elevated SCM token from the `landing-zone-scm-tokens`
  Secret. If the token is missing or under-scoped, returns 503 with an
  explicit message — escalate to operators rather than retrying.
- Creates the repo + seeds files in a single atomic operation per provider
  (GitHub: auto-init then Contents API; GitLab: project create + commit
  with all files in one call; AzDO: pending).
- Adds the requester as a project-level Developer (GitLab; on GitHub
  membership is implicit via the org token's scopes).

## From this plugin (MCP)

If your Claude session has the `platform-mcp` server (loaded from the
plugin's `.mcp.json`), the listing variant of this endpoint is available
as `list_projects(org)`. The create variant is exposed as the REST endpoint
for now — see the SPA's "New Project" tab or call the endpoint directly.

## Fallback: direct provider API

When the landing zone is unreachable (off-network, outage, etc.), you can
still create the repo manually. You'll need a token with the elevated
scopes documented in `~/platform-modules/common/scm.tf:13-29`.

### GitHub

```
gh repo create <org>/<name> --private --add-readme
gh api repos/<org>/<name>/contents/dev/blueprint.yaml \
  -X PUT \
  -f message="seed blueprint" \
  -f content="$(base64 -i blueprint.yaml)"
```

### GitLab

```
glab project create --group=<group-id> --name=<name> --visibility=private
glab repo file create <name>/dev/blueprint.yaml \
  --content "$(cat blueprint.yaml)" \
  --message "seed blueprint"
```

### Azure DevOps

```
az repos create --name <name> --org https://dev.azure.com/<org> \
  --project <team-project>
# then push the seed commit from a local clone
```

In all cases the seed must include at minimum: `README.md`, `.gitignore`,
`<env>/blueprint.yaml` with `name`, `users.view: [<your email>]`,
`users.debug: [<your email>]`, `slack.channel`, and a `$schema` pointer
to `~/platform-static/schemas/blueprint.json` (the path is publicly
hosted at `https://raw.githubusercontent.com/lwsa-tech/platform-static/main/schemas/blueprint.json`).

## After the repo exists

ArgoCD's ApplicationSet generator polls the org and discovers the new repo
within ~1 minute. To force a refresh:

```
argocd appset get <appset> --grpc-web --hard-refresh
```

…or click "Refresh" on the AppSet in the ArgoCD UI.

The first sync creates the Namespace + AppProject + RoleBindings. After
that, each push to the default branch triggers a re-sync.

## Things to avoid

- **Do not** add yourself to the GitLab *group* — even read access on the
  group cascades to every project and breaks isolation. The landing zone
  adds you as a *project*-level Developer only.
- **Do not** rename the repo after creation — see the `project-lifecycle`
  skill. Delete + recreate if you really need a new name.
- **Do not** copy a blueprint from another project verbatim without
  changing the `name` field; the name drives the namespace and AppProject.
