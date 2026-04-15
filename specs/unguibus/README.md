# unguibus specs

Normative specifications for [unguibus](https://github.com/Unguibus/unguibus).

---

## Index

| Spec | Covers |
|------|--------|
| [events.md](./events.md) | CloudEvents conformance, event type grammar, reserved namespace, publishedAt extension, source conventions, delivery formatting |
| [persistence.md](./persistence.md) | Database location, schema, watermark semantics, directory normalization, retention sweep |
| [config.md](./config.md) | Config file location, TOML schema, defaults, validation rules, hot-reload diff semantics |
| [agent-loop.md](./agent-loop.md) | Loop algorithm, dirty flag, spawn command selection, spawn storm containment, watchdog, startup pid reconciliation, directory takeover |
| [connectors.md](./connectors.md) | Connector loop, hash algorithm, run completion, failure handling, state lifecycle |
| [hooks.md](./hooks.md) | Hook set, combined endpoint, timeout, pid injection, lifecycle events, session state changes, event delivery, failure handling |
| [rest-api.md](./rest-api.md) | All REST endpoints, request/response shapes, status codes, error format, validation failures |
| [mcp.md](./mcp.md) | MCP server registration, tool list, error handling |
| [cli.md](./cli.md) | CLI binary, commands, flags, exit codes |
| [deployment.md](./deployment.md) | Platform support, service units, install/uninstall flow, startup hook verification, UNGUIBUS_HOME |
| [registered-directories.md](./registered-directories.md) | `[[registered]]` config, `.unguibus.toml` local subscriptions, `unguibus register`, `GET /registered` |

---

## Relationship to design

Design docs (`designs/unguibus/`) explain *why* each subsystem works the way it does — rationale, key decisions, incident history. This directory holds the normative contract: *exactly what an implementation must do*, in MUST/SHOULD/MAY statements that tests can verify.

Write or update a spec when you're about to implement a component (so the contract is clear before code) or when you discover the current spec doesn't match what's shipped (fix the spec, then fix the code or vice versa — don't silently diverge).
