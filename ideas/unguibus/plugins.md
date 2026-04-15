# Plugins: bundles of types, integrations, and actions

**Status:** Rejected — decided on built-in providers (`github`, `http`, `shell`) instead of a plugin system. See `designs/unguibus/connectors.md`.

A *plugin* is the largest bundle unit: one package that ships everything needed to read from and write to an external system — connector types, integrations (pre-wired connector instances), and delivery-action types. A plugin MAY also co-install a separate MCP server alongside unguibus's own (see "MCP surface" below). Installing the plugin gives the user full round-trip coverage of that system.

## Why this might matter

- The three adjacent ideas — typed connectors (`connector-types.md`), grouped connectors (`integrations.md`), and pluggable delivery actions (`delivery-actions.md`) — each solve one slice. A real vendor binding needs all three at once.
- For GitHub: a `gh` connector type (read), a `gh-push` / `gh-comment` action type (write), and an `integration` bundle that pre-wires both to a set of repos. Shipping those piecemeal means a user assembles four things; shipping them as "the GitHub plugin" means one install. Agent-driven writes (`gh_create_issue`, `gh_close_pr`) are an MCP-tools question — orthogonal, see below.
- Plugins are the distribution unit. Types/integrations/actions are the internal primitives a plugin author composes.

## What it might look like

```toml
[[plugins]]
name = "github"
version = "0.3.0"
source = "github:unguibus-org/plugin-github"

[plugins.github.config]
token_env = "GITHUB_TOKEN"
```

The plugin's manifest declares what it contributes:

```toml
# inside the plugin
[plugin]
name = "github"
version = "0.3.0"

provides_connector_types = ["gh"]                       # see connector-types.md
provides_action_types = ["gh-comment", "gh-close"]      # see delivery-actions.md
provides_integrations = ["github-repo"]                 # see integrations.md
# MCP surface: if present, a standalone MCP server the installer registers
# via `claude mcp add <name> -- …` alongside unguibus's own.
mcp_server = { name = "gh", command = "bun ./mcp.ts" }
```

`unguibus plugin install github` pulls the package, registers its types/actions with the server, and exposes the integration shape for the user to instantiate.

### MCP surface

Plugins do **not** extend unguibus's own MCP server. That server exposes unguibus's fixed action set (`publish_event`, `subscribe`, etc.) and stays fixed — no dynamic tool registration, no plugin-as-MCP-host complexity.

If a plugin wants to give Claude sessions agent-driven writes into its external system (e.g. `gh_create_issue`), it ships a **separate MCP server** as part of the package. `unguibus plugin install <name>` registers that server via `claude mcp add <plugin-name> -- …` alongside unguibus's own. Uninstall removes it. Claude sees two MCP servers: `unguibus` (core actions) and `gh` (plugin tools). They don't share process or surface.

Costs this buys us:

- unguibus's MCP server stays small, versioned, and auditable. No plugin sandboxing, no tool-schema validation, no dynamic dispatch.
- Plugins are free to use whatever MCP SDK / runtime / transport they want.
- If a plugin's MCP server is broken, the rest of unguibus keeps working.

Costs this imposes:

- "One install gets you everything" weakens — users see multiple MCP servers in `claude mcp list`, not one unified surface.
- Tools from different plugins can't see each other at the MCP layer (they communicate via events instead, which is arguably the right answer anyway).

This is the v1 answer. If plugins prove load-bearing and users want a single MCP surface, we can revisit dynamic registration later — but adding it is cheap once plugins exist; removing it if it bloats is expensive.

### Initial candidates

- **`github`** — wraps `gh` CLI. Connector types for PRs/issues/commits/checks; action types for commenting, labeling, closing; optional co-installed MCP server for agent-driven writes.
- **`launchdarkly`** — wraps the LD CLI. Connector types for flag changes; action types for flag updates; optional co-installed MCP server for agents to query/flip flags in ephemeral test envs. (The LD Node SDK — see `launchdarkly-sdk.md` — is separate; that's unguibus *using* LD for its own telemetry, not a plugin exposing LD to users.)

## Open questions

- **Naming / conceptual layering.** "Plugin" sits above "integration," which sits above "connector type" and "action type." Is that four levels too many? Could plugin and integration collapse (a plugin *is* an integration plus type contributions)? Resolve before any of these graduate.
- **Distribution + trust.** A plugin runs arbitrary code — connector commands, action commands, and the co-installed MCP server if present. Same trust question as integrations, multiplied. Signing? Curated list? "You run it at your own risk"?
- **Versioning.** Plugins bring their own version; they depend on a range of unguibus server versions. Need a compatibility contract before the first plugin ships externally.
- **Isolation.** Does a buggy plugin crash the server? Do plugins run in their own process, or inline? Inline is simpler; out-of-process is safer.
- **Dependency on other primitives.** A plugin depending on an action type from a different plugin — allowed? Required ordering on install?
- **Scope check.** Same concern as integrations: is plugin-as-package-manager inside unguibus scope ("event-driven execution") or is it drift into tooling? Counter: every event-driven system eventually needs a way to bundle domain adapters; doing it deliberately beats doing it accidentally.

## Related
- `ideas/unguibus/connector-types.md` — read side (ingress primitives a plugin provides)
- `ideas/unguibus/delivery-actions.md` — write side (egress primitives a plugin provides)
- `ideas/unguibus/integrations.md` — pre-wired connector bundles; plugins may emit these as their user-facing surface
- `ideas/unguibus/launchdarkly-sdk.md` — distinct: unguibus-as-LD-consumer (telemetry), not a user-facing plugin
