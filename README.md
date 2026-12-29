# platform-dev-plugin

Claude Code plugin for developers on the lwsa-tech platform. Bundles:

- **Skills** — convention cheatsheet, blueprint authoring, project bootstrap, sealing, db-shell, custom domains, path routing, image workflow, troubleshooting, project lifecycle, request-trust.
- **MCP** — connects to the platform's MCP server at `https://landing-zone.platform.lwsa.tech/mcp` (served by the landing-zone backend; OAuth via Keycloak).

## Install

This repository is also the marketplace (`lwsa-platform`) that lists the plugin. From a terminal:

```
claude plugin marketplace add lwsa-tech/platform-dev-plugin
claude plugin install platform-dev@lwsa-platform
```

Authentication to the MCP endpoint uses the platform's Keycloak. The first call triggers the OAuth flow; subsequent calls reuse the bearer.

## Update

Claude Code does not update this plugin by itself until you turn that on. Do it once: type `/plugin` in a session, open the **Marketplaces** tab, select `lwsa-platform` and enable auto-update. From then on Claude Code looks for a new version when it starts.

To update right away, from a terminal:

```
claude plugin marketplace update lwsa-platform
claude plugin update platform-dev@lwsa-platform
```

Then restart Claude Code, or type `/reload-plugins` in an open session.

`plugin.json` has no `version` on purpose: without it, every commit on `main` counts as a new version. With a fixed `version`, users stay on their old copy until that text changes.

## What this plugin is *not*

- Not the landing zone itself. The landing zone (REST + SPA + MCP) lives in [`lwsa-tech/platform-landing-zone`](https://github.com/lwsa-tech/platform-landing-zone) and is deployed by the operators.
- Not a substitute for `platform-modules` access. Operators install `platform-modules` skills directly from that repo; devs use this plugin instead.

## Repository layout

```
.claude-plugin/plugin.json   # plugin manifest
.mcp.json                    # MCP server reference
skills/<skill>/SKILL.md      # one directory per skill
.github/dependabot.yml       # GitHub Actions weekly bumps
```

## Status

All 13 skills have full content: 4 load-bearing (`convention-cheatsheet`,
`dev-onboarding`, `create-project`, `seal-secret`), `path-routing`, and 8
fleshed out from the original stubs (`author-blueprint`, `helm-chart-author`,
`images-and-registry`, `db-shell`, `custom-domain`, `troubleshoot`,
`request-trust`, `project-lifecycle`).
