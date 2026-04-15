# unguibus

A Bun server that acts as a local event log for building event-driven Claude integrations. Events flow in from external sources, trigger Claude Code executions, and Claude can emit events back — enabling fully looping, chained automation pipelines.

---

## Purpose

unguibus is designed to run on localhost only. Its primary use case is event-driven Claude Code execution: external tools, scripts, or Claude hooks publish events into the log, and Claude Code sessions running in subscribed working directories react by picking up the events. Those sessions can publish further events, creating composable, chained pipelines.

**Routing key.** Subscriptions and delivery are keyed by **working directory (cwd)**, not session id. A directory represents the durable identity of a project; session ids are ephemeral (new on every `claude` invocation, rotated by fork, invalidated by Claude-side session-store edits). The loop spawns `claude --continue` in the subscribed cwd to resume the most recent session there, falling back to a fresh `claude` invocation when the cwd has no prior transcripts. See [R7 #1 in DECISIONS.md](./DECISIONS.md) for the full rationale.

**Two primitives: events and tasks.** unguibus routes two distinct kinds of traffic:

- **Events** — broadcast CloudEvents published into the shared event log. Subscriptions (config-only; declared in `[[subscriptions]]`) map `pattern → cwd`, so a cwd receives every event whose `type` matches one of its configured patterns.
- **Tasks** — point-to-point messages enqueued directly to a specific cwd's inbox. No pattern, no broadcast, no subscription: the cwd *is* the address.

The agent loop merges both sources when it wakes for a cwd: pending pattern-matched events plus undelivered tasks are assembled into one prompt and handed to the Claude session. See [R7 #5 in DECISIONS.md](./DECISIONS.md) for the split's full rationale.

---

## Packages

### `packages/server/` — `@unguibus/server`

The Bun server: event log, agent loop, connectors, hook endpoints, REST API, CLI, and MCP server.

### `packages/console/` — `@unguibus/console`

A read-only React web UI served by the unguibus server at `GET /console`. Observability only — no mutations. Four views: Queues, Connectors, Subscriptions, Agent running status. Polls REST introspection endpoints at 1–2s. Both packages share a single SemVer version and release together.

---

## Design sub-files

Each subsystem has its own design doc covering rationale and key decisions. Normative requirements (MUST/SHOULD/MAY) live in [`specs/unguibus/`](../../specs/unguibus/).

- [event-schema.md](./event-schema.md) — CloudEvents choice, publishedAt, type grammar, reserved namespace, source conventions
- [persistence.md](./persistence.md) — SQLite, directory normalization, no dynamic subscriptions, retention, watermarks
- [config.md](./config.md) — config-only subscriptions, hot reload, UNGUIBUS_HOME, validation philosophy
- [agent-loop.md](./agent-loop.md) — dirty flag, adaptive backoff, spawn storm incident and containment, watchdog, startup reconciliation, directory takeover
- [connectors.md](./connectors.md) — "any command as event source", hash-based dedup, minimal payload, failure alerting
- [hooks.md](./hooks.md) — three purposes, combined endpoint, timeout, fire-and-forget, self-event filter, pid on every hook
- [api.md](./api.md) — action layer, three parallel entry points, directory-as-query-param, single-item actions
- [deployment.md](./deployment.md) — Linux/macOS first, service unit, four-action install, startup verification, UNGUIBUS_HOME sandbox
- [registered-directories.md](./registered-directories.md) — per-project `.unguibus.toml` local config, `[[registered]]` global entries, `unguibus register` command

---

## Work order

When the dev has bandwidth for a new slice, pick from this list in order. This section is the designer → dev coordination channel; the designs-repo commit is the signal.

~~1. **R7 #5 task-queue implementation**~~ — landed in v0.1.0.
~~2. **Console UI**~~ — landed in v0.1.0.
~~3. **MCP server**~~ — landed in v0.1.0.
~~4. **Compiled `unguibus` binary**~~ — landed in v0.1.0.
~~5. **Startup hook verification polish**~~ — landed in v0.1.0.
~~6. **Directory-keyed routing pivot**~~ — landed 2026-04-13 as an incident-mode rebuild (R7 #1).

Post-v0.1.0 work order is in [ROADMAP.md](./ROADMAP.md).
