# Integrations: grouping connectors

**Status:** sketch

Today connectors are flat entries in `config.toml` — each one is an independent `[[connectors]]` block with a command, interval, and event-type mapping. An "integration" would be a named bundle of related connectors (plus maybe actions, MCP tools, or hook handlers) that a user installs and manages as one unit.

## Why this might matter

- Real-world use cases rarely involve a single connector. "Watch GitHub" means commits, PRs, issues, reviews, checks — five or more connectors that share auth, rate-limit budget, and naming conventions. Flat config forces the user to assemble and maintain that bundle by hand.
- Sharing concerns across connectors in a bundle: one GitHub token, one rate-limit budget, one `source` prefix (`github:...`), coordinated on/off switching.
- Distribution: "install the github integration" is a product-shaped unit. "Add 5 connector entries with these exact commands" is not.
- Upgrades: an integration author ships v1.2 that adjusts event types or adds a new connector; a user runs `unguibus integration upgrade github` once instead of editing five entries.

## What it might look like

```toml
[[integrations]]
name = "github"
version = "1.2.0"
source = "github:unguibus-org/integration-github"   # or a local path

[integrations.github.config]
token_env = "GITHUB_TOKEN"
repos = ["Unguibus/unguibus", "Unguibus/designs"]
```

The integration itself declares its connectors, actions, and any hook handlers in its own manifest — unguibus loads the manifest, instantiates the connectors under the integration's namespace, and surfaces them in `/connectors` with an `integration: "github"` tag.

Uninstalling (`unguibus integration remove github`) tears down every connector the integration introduced. No orphan entries.

## Open questions

- **Authoring surface.** Is an integration a directory with a manifest + scripts? A single TS module the user imports? A Bun-buildable package?
- **Trust model.** Connectors run arbitrary shell commands. An integration shipped by a third party multiplies that trust surface — do we need signing, a review list, or just "users are on their own, same as `npm install`"?
- **Distribution.** GitHub repo + tag? npm? Bun's registry? Or start with "local paths only" and let distribution emerge?
- **Overlap with connectors.** If the answer to "what's an integration?" is "a named group of connectors plus optional glue," is that a new primitive or just a connector-group field?
- **Graduation path.** A user's ad-hoc `[[connectors]]` in `config.toml` — can they be promoted to an integration in place, or does that require a rewrite?
- **Scope check.** unguibus scope is event-driven execution. Integrations are packaging — is that in-scope (they're just connector bundles) or adjacent (they're a package manager)?

## Related
- `designs/unguibus/DESIGN.md` §Components/Connectors — current flat connector model
- `ideas/unguibus/subscription-keys.md` — agent-name keying would pair naturally with integration-scoped agent names (`github:reviewer`, etc.)
