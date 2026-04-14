# unguibus

A Bun server that acts as a local event log for building event-driven Claude integrations. Events flow in from external sources, trigger Claude Code executions, and Claude can emit events back — enabling fully looping, chained automation pipelines.

---

## Purpose

unguibus is designed to run on localhost only. Its primary use case is event-driven Claude Code execution: external tools, scripts, or Claude hooks publish events into the log, and Claude Code sessions running in subscribed working directories react by picking up the events. Those sessions can publish further events, creating composable, chained pipelines.

**Routing key.** Subscriptions and delivery are keyed by **working directory (cwd)**, not session id. A directory represents the durable identity of a project; session ids are ephemeral (new on every `claude` invocation, rotated by fork, invalidated by Claude-side session-store edits). The loop spawns `claude --continue` in the subscribed cwd to resume the most recent session there, falling back to a fresh `claude` invocation when the cwd has no prior transcripts. See [R7 #1 in DECISIONS.md](./DECISIONS.md) for the full rationale.

**Two primitives: events and tasks.** unguibus routes two distinct kinds of traffic:

- **Events** — broadcast CloudEvents published into the shared event log. Subscriptions (config-only; declared in `[[subscriptions]]`) map `pattern → cwd`, so a cwd receives every event whose `type` matches one of its configured patterns.
- **Tasks** — point-to-point messages enqueued directly to a specific cwd's inbox. No pattern, no broadcast, no subscription: the cwd *is* the address.

The agent loop merges both sources when it wakes for a cwd: pending pattern-matched events plus undelivered tasks are assembled into one prompt and handed to the claude session. See [R7 #5 in DECISIONS.md](./DECISIONS.md) for the split's full rationale.

### Phase 1 scope

The Phase 1 cut — the set of components that MUST be present for the `0.1.0` tag — consolidates the "Phase 1 requirement" blocks distributed across §Components and §Deployment into one checklist:

- **Agent Loop** (§Components/Agent Loop) — dirty flag, adaptive backoff, spawn via `claude --continue` (with new-session fallback) in the subscribed directory, startup pid reconciliation, directory takeover (explicit kill-old-pid branch, not idempotent compare).
- **Watchdog** (§Components/Agent Loop/Watchdog) — `warnAfter`/`killAfter` thresholds, warning delivery via `additionalContext`, kill-and-reset backstop. Ships with the loop; loop step 6.
- **Connectors** (§Components/Connectors) — SHA-based dedup, per-connector timeout, exit-code backoff.
- **REST API** (§Components/REST API) — all action verbs plus the four read-only introspection endpoints (`/queues`, `/connectors`, `/subscriptions`, `/agent-status`) that feed the console.
- **MCP Server** (§Components/MCP Server) — standalone Bun script exposing unguibus's action set; one of three parallel entry points.
- **CLI** (§Components/CLI) — compiled single-file `unguibus` binary via `bun build --compile`. Source-path + `bun run …` is a dev workaround, not a shipping state.
- **`unguibus install`** (§Deployment) — hooks + MCP registration + service unit + agent-context (`~/.claude/UNGUIBUS.md` and a `CLAUDE.md` reference), as a single install flow. Any subset is a dev install.
- **Startup hook verification** (§Deployment) — server exits with code 2 if any of the 7 hook entries are missing from `~/.claude/settings.json`.
- **Config validation** (§Config validation) — `warnAfter < killAfter` and grammar checks enforced at load; invalid configs rejected rather than silently limped.
- **Claude Hooks** (§Components/Claude Hooks) — all 7 hooks (`SessionStart`, `SessionEnd`, `Stop`, `PreToolUse`, `PostToolUse`, `Notification`, `UserPromptSubmit`) installed and wired.
- **Persistence & Event Schema** (§Persistence, §Event Schema) — SQLite schema, CloudEvents 1.0 conformance, reserved `service.unguibus.*` namespace.
- **Console** (§Packages/`packages/console`) — **required**, not a follow-up. The read-only UI (React web app or Electron desktop) is the operator's live window into the system (Queues, Connectors, Subscriptions, Agent running status). When something goes wrong — a connector stuck, a wedged spawn, the loop gone quiet — the console is the diagnosis surface. The four REST introspection endpoints exist specifically to feed it. A Phase 1 release without the console ships a server whose only debugging interface is `curl … | jq` against endpoints the user has to memorize; that is not a shipping state for a local-user tool. Shipping Phase 1 without the console also means no UI to observe the server's own operation during real workflows — exactly when operator visibility matters most. (Implementation note: Bun's CommonJS/ESM interop with Electron's native bindings is incompatible; console may ship as web-only UI on Vite dev server, satisfying Phase 1 visibility requirement without native app overhead.)

A release candidate missing any of the above is not a Phase 1 candidate. "Missing" includes stubbed-out packages, hand-registered replacements for automated flows, and silently-disabled safety checks — the bar is "works end-to-end on a fresh machine via `unguibus install`," not "works on the developer's machine with manual setup."

### Work order

When the dev has bandwidth for a new slice, pick from this list in order. This section is the designer → dev coordination channel and is updated whenever priorities shift; the designs-repo commit itself is the signal.

1. **R7 #5 task-queue implementation** — §Components/Actions + DECISIONS.md R7 #5. Supersedes the earlier `send_system_message` slice (R7 #2, now obsolete). Ship the `directory_tasks` table, `enqueue_task` / `list_tasks` / `cancel_task` actions, REST routes (`POST /directories/:cwd/tasks`, `GET`, `DELETE /tasks/:id`), MCP tools, CLI verbs, and the delivery merge (tasks block first, then R7 #3 event groups) in one slice. Remove the old `send_system_message` + `subscribe` / `unsubscribe` / `list_subscriptions` paths (REST, MCP, CLI, service, DB `subscriptions` table) in the same PR. No back-compat — wipe DB on upgrade. This is the *arbitrary-signaling channel* the designer uses to redirect the dev agent, so every item below is easier to re-scope after it lands.
2. **Console UI** (`packages/console/`) — §Packages/`packages/console`. Four views (Queues, Connectors, Subscriptions, Agent running status) polling the REST introspection endpoints. Large slice; the only operator-visibility surface; Phase 1 required. React + Vite web app (recommended due to Bun/Electron native binding incompatibility); native Electron transport optional post-Phase 1. Start after #1 lands so `/queues` has live task traffic to render during console bring-up.
3. **MCP server** — §Components/MCP Server. Partially landed in the R7 #1 pivot recovery; finish, wire into `unguibus install` for `claude mcp add unguibus …`, and add the three R7 #5 task tools once slice #1 lands.
4. **Compiled `unguibus` binary** — §Components/CLI. `bun build --compile` producing a single-file executable. Blocks the shippable form of `unguibus install` — without the compiled binary, install has to point at a dev's source checkout.
5. **Startup hook verification polish** — §Deployment. Already landed as PR #7; verify it actually exits 2 on missing hooks and produces the documented error message before calling it done.
6. ~~**Directory-keyed routing pivot**~~ — landed 2026-04-13 as an incident-mode rebuild (R7 #1). See the `[Unreleased]` BREAKING entry in CHANGELOG.md. Remaining cleanup (failing tests updated for the directory surface) belongs to slice #1's PR or a follow-up test sweep.

---

## Packages

The unguibus repo is a monorepo containing two packages:

### `packages/server/` — `@unguibus/server`

The Bun server that is the subject of most of this design document: event log, agent loop, connectors, hook endpoints, REST API, CLI, and MCP server. When this document says "unguibus" without qualification, it means this package.

### `packages/console/` — `@unguibus/console`

A **read-only** React web UI (served via Vite dev server; Electron desktop wrapper optional post-Phase 1) that introspects a running unguibus server. Its purpose is observability — a single local user watching what the server is doing. Phase 1 requirement: all four views functional and polling REST endpoints at 1–2s intervals.

**Scope (what it shows):**

- **Queues** — pending-event counts per subscription, oldest-pending timestamps, recent event throughput.
- **Connectors** — configured connectors, their last-run times, last exit codes, current backoff state, and recent failure counts.
- **Subscriptions** — config-declared subscriptions (pattern → directory) with each directory's watermark. Subscriptions are config-only (R7 #5); the view reflects `[[subscriptions]]` in `config.toml`.
- **Agent running status** — agent loop state (idle / running / which directory is currently spawning), `dirty` flag, last-tick time, recent loop cadence.

**Scope (what it does NOT do):**

- No mutations. The console does not publish events, subscribe, or modify any server state. It has no buttons that change anything. This is a load-bearing scope boundary — the console is an observer, not a controller.
- No session discovery or lifecycle. Session listing / resumption / relocation belong to clawnchpad and sidle; the console only shows directories that already appear in unguibus's own state.
- No log or transcript viewing. Raw Claude session transcripts are outside unguibus's data model.

**Communication:** HTTP-only against the server's existing REST API, extended with a small set of read-only introspection endpoints (see REST API under Components). The console never opens the SQLite DB file directly. Default polling interval: 1–2 seconds; SSE live-stream upgrade deferred until polling proves insufficient.

**Versioning and release:** both packages share a single SemVer version (the root `package.json` version is authoritative per `processes/source-control.md`). The server and console bump, tag, and release together. A single `CHANGELOG.md` at the repo root covers both, with `[server]` / `[console]` entry prefixes where scope isn't obvious.

**Phase 1 requirement.** The console is **required**, not deferred. Its four views (Queues, Connectors, Subscriptions, Agent running status) are the only operator surface into what the server is doing — the REST introspection endpoints exist specifically to feed the console, and a server running with no UI on top of those endpoints is asking a user to `curl | jq` their own diagnostics, which is not a shipping state for a local-user tool. "Both packages share a single version and release together" cashes out as: if the console isn't ready, the Phase 1 release isn't ready. A stubbed `packages/console/` that prints "not yet implemented" blocks the 0.1.0 tag the same way a missing `unguibus install` does.

The minimum Phase 1 console is: all four views read from the existing REST endpoints, update on a 1–2s poll, and show current state (no history graphs, no filtering, no authentication). "Minimum" is not "deferred" — those four views landing is the bar.

---

## Event Schema

Events follow the [CloudEvents 1.0 spec](https://cloudevents.io/):

```json
{
  "specversion": "1.0",
  "id": "<auto-generated uuid>",
  "source": "<uri-reference per CloudEvents>",
  "type": "<dot-separated type string>",
  "time": "<iso8601 timestamp — occurrence time, caller-provided or server now>",
  "datacontenttype": "application/json",
  "data": { ... }
}
```

`specversion` and `datacontenttype` are protocol constants (always `"1.0"` and `"application/json"`). They are not stored per-event; they're added back to event responses at the API boundary. `POST /events` rejects (400) any request that supplies non-default values for these fields and logs the rejection with the submitted values — if an external publisher sends a different spec version or content type, the caller gets an immediate, visible failure rather than silent misrepresentation.

**`publishedAt` (unguibus extension).** unguibus additionally stamps each event with a `publishedAt` timestamp (ISO 8601, server-assigned on accept). `time` is the *occurrence* time (what the event represents, per CloudEvents spec) and is used for display. `publishedAt` is the *ingestion* time and drives delivery ordering and watermark comparisons — this prevents backfilled or past-dated events from being silently skipped by directories whose `lastUpdated` is already ahead of the caller's `time`. It is not part of the CloudEvents envelope but is returned alongside the envelope fields in all API responses (`POST /events`, `GET /events`, `get_pending_events`, `claim_pending_events`) as a top-level `publishedAt` key.

**Event `id` grammar.** When caller-provided, `id` must be a non-empty string of 1–256 characters, no control characters (matches `^[\x20-\x7E]{1,256}$` — printable ASCII only, to keep URLs, logs, and DB indexes well-behaved). Server-generated `id`s are UUIDv4.

**Source conventions.** `source` must be a valid URI-reference per CloudEvents 1.0. unguibus-internal publishers use a `urn:unguibus:*` scheme for stable identity:
- **Hooks** — `urn:unguibus:hook:<cwd-encoded>` where `<cwd-encoded>` is the absolute cwd with `/` replaced by `-` (matches Claude Code's own transcript-directory encoding under `~/.claude/projects/`). Using cwd — not session id — lets the self-event filter match cwd-keyed routing directly. The session id is carried in event `data` for display and cross-reference.
- **Connectors** — `urn:unguibus:connector:<name>` (default; override via `[[connectors]] source`)
- **Server-emitted events** — `urn:unguibus:server`

External publishers (CLI, user scripts, webhook proxies) can supply any valid URI-reference (`https://...`, `urn:...`, etc.).

### Event Type Convention

Event types are dot-separated strings following the pattern:

```
<category>.<origin>.<action>.<resource...>
```

Category describes the kind of origin (e.g. `service`, `local`, `agent`). Origin identifies the system the data is about — distinct from the CloudEvents `source` field, which identifies who published the event.

Examples:
- `service.github.repo-updated.microsoft.vscode`
- `service.github.pr-updated.unguibus.designs.104`
- `service.slack.message-posted.general`
- `local.filesystem.file-changed.etc-hosts`
- `agent.claude.pre-tool-use.<sessionId>`

Wildcards (`*`) are supported in subscription patterns. A `*` matches exactly one segment, and the pattern must match the full type (same number of segments). For example, `service.slack.*` matches `service.slack.message-posted` but not `service.slack.message-posted.general`.

**Grammar.** Event types and subscription patterns must match the regex `^[a-zA-Z0-9-]+(\.([a-zA-Z0-9-]+|\*))*$` — one or more dot-separated segments, each either an alphanumeric/hyphen string or (for patterns only) a bare `*`. Empty segments, leading/trailing dots, and non-segment wildcard characters are rejected at the API boundary: `publish_event` rejects invalid `type`, and the config loader rejects any `[[subscriptions]]` entry with an invalid `pattern` (fails startup / hot-reload with a `service.unguibus.config-invalid` event). The same grammar enforces both ends so malformed values never enter the DB.

**Reserved types.** The `service.unguibus.*` namespace is reserved for events emitted by the unguibus server itself; external publishers must not use it (rejected at `publish_event`). Current reserved types:

- `agent.claude.<hook-name>.<sessionId>` — lifecycle events, one per Claude hook (`session-start`, `session-end`, `stop`, `pre-tool-use`, `post-tool-use`, `notification`, `user-prompt-submit`); published by hook scripts. The type suffix carries the session id (stable for a given Claude session) while the `source` URN carries the cwd (stable for routing) — the two serve different audit and routing purposes.
- `service.unguibus.spawn-failed.<cwd-encoded>` — emitted after `spawnFailures` crosses the threshold (default 3) for a subscribed directory
- `service.unguibus.connector-failed.<name>` — emitted after N consecutive connector command failures (default 3)

**Convention: user messages are tasks, not events (R7 #5, R7 #8).** The `user_message` queue on each cwd is the channel for operator / orchestrator / agent-to-agent out-of-band text; enqueue via `enqueue_task(directory, "user_message", text)` or the `send_user_message` sugar. User messages deliver through the task-queue path — they are NOT CloudEvents and are NOT in the event log. The older `system-message.<cwd-encoded>` event-type convention (R7 #2) is obsolete; the `system_message` queue name (R7 #5) was renamed to `user_message` by R7 #8 so the receiving agent reads them as user-voiced directives rather than passive context. Agents that want to observe other cwds' user messages cannot do so with a pattern subscription; task queues are point-to-point by design — build an audit consumer by writing to both the target cwd and the observer cwd's `user_message` queue at enqueue time.

---

## Persistence

Events are stored in SQLite on disk via Bun's built-in SQLite bindings. The database survives server restarts.

Database location (platform-specific):
- **Linux:** `~/.local/share/unguibus/unguibus.db`
- **macOS:** `~/Library/Application Support/unguibus/unguibus.db`
- **Windows:** `%LOCALAPPDATA%\unguibus\unguibus.db`

The database stores:
- **Events** — `id` (PK), `source`, `type`, `time`, `publishedAt`, `data` (JSON). One row per accepted event. Append-only; pruned by retention only.
- **Directory tasks** — `id` (PK), `directory`, `queueName`, `text`, `sender` (nullable), `enqueuedAt`, `deliveredAt` (nullable). One row per enqueued task. Each cwd has multiple named queues, distinguished by `queueName` (`^[a-z][a-z0-9_]*$`, max 64 chars; `user_message` is the channel used by the `send_user_message` sugar but is not a restricted name). Undelivered tasks (`deliveredAt IS NULL`) feed the delivery merge, grouped by `queueName`; delivered tasks are kept for audit until the retention sweep clears them alongside events. See R7 #5 in DECISIONS.md.
- **Directory state** — `directory` (PK), `lastUpdated`, `pendingLastUpdated`, `pid`, `lastHookTime`, `pendingWarning`, `spawnFailures`, `spawnBackoffUntil`, `lastKnownSessionId`. Rows are created when a directory is first referenced — by a `[[subscriptions]]` entry at config load, a task being enqueued to it, or a hook arriving from it. `lastKnownSessionId` is informational (most-recent session id reported by a hook from this cwd) — used for diagnostics and display, never for routing.
- **Connector state** — previous output hash and `lastRunTime` per connector (one row per `[[connectors]]` entry, keyed by `name`).

**No dynamic subscriptions table.** Subscriptions are config-only (`[[subscriptions]]` in `config.toml`, hot-reloaded). There is no runtime `subscribe` / `unsubscribe` action and no DB subscriptions table; the single source of truth for who-receives-what patterns is the config file. See R7 #5 in DECISIONS.md for the rationale (cwd routing makes every target knowable at authoring time; dynamic subscriptions were a workaround for session-id ephemerality and are obsolete).

**Schema hints (non-normative).** The hot-path queries are "events matching a type pattern since a watermark" (agent loop + delivery) and "events older than TTL" (retention sweep). An index on `(type, publishedAt)` serves the former; an index on `(publishedAt)` covers the latter and event-history ordering.

**Directory normalization.** Paths are normalized before use: absolute, symlinks resolved, trailing slash removed. Two configs that refer to the same underlying directory via different spellings (`~/proj`, `/home/alice/proj`, `/home/alice/./proj`) collapse to a single row. Worktrees are distinct directories on disk and therefore distinct routing keys — this is the intended behavior; a worktree is a separate project context.

### Retention

Events expire after `defaultTTL` (default 48h). Expired events are pruned by a dedicated sweep that runs on startup and every `pruneInterval` thereafter (default 5m). The sweep also deletes delivered tasks older than `defaultTTL`, orphaned directory rows, and orphaned connector state — a connector-state row is *orphaned* when its `name` is no longer present in the current config; a directory row is *orphaned* when no config-defined subscription references it, it has no undelivered tasks in `directory_tasks`, its `pid` is null, and it has had no hook activity for `directoryTTL` (default 30d). Directory rows referenced by a config subscription OR holding undelivered tasks are never swept — they carry the durable watermark and inbox for that cwd and must survive across quiet periods.

---

## Config

Server config and subscriptions live in a platform-specific location:
- **Linux:** `~/.config/unguibus/config.toml`
- **macOS:** `~/Library/Application Support/unguibus/config.toml`
- **Windows:** `%APPDATA%\unguibus\config.toml`

Note: on macOS, both config and DB live under `~/Library/Application Support/unguibus/` because macOS lacks a separate user-config directory convention. On Windows, config uses `%APPDATA%` (roaming) while the DB uses `%LOCALAPPDATA%` (machine-local) — state that shouldn't roam across machines stays local, while config that a user might want to sync can.

**Override for dev / testing:** set `UNGUIBUS_HOME=<dir>` to relocate config, DB, and hook scripts all under a single directory (`$UNGUIBUS_HOME/config.toml`, `$UNGUIBUS_HOME/unguibus.db`, `$UNGUIBUS_HOME/hooks/`). Gives isolated sandboxes for tests and dev without touching the real user install.

```toml
[server]
port = 47666
loopInterval = "3s"
backoffFactor = 1.0
maxEventsPerDelivery = 50
configReloadInterval = "30s"

[retention]
defaultTTL = "48h"
directoryTTL = "30d"
pruneInterval = "5m"

[watchdog]
warnAfter = "20m"
killAfter = "30m"

[[subscriptions]]
pattern = "service.github.pr-created.unguibus.*"
directory = "/home/alice/code/unguibus"
prompt = "A new PR was opened. Review the diff against DESIGN.md and leave self-review comments."

[[subscriptions]]
pattern = "service.github.pr-updated.unguibus.*.*"
directory = "/home/alice/code/unguibus"

[[subscriptions]]
pattern = "service.slack.message-posted.*"
directory = "/home/alice/code/slack-bot"

[[connectors]]
name = "gh-designs-commits"
command = "gh api repos/unguibus/designs/commits?per_page=1"
interval = "5m"
type = "service.github.repo-updated.unguibus.designs"

[[connectors]]
name = "etc-hosts"
command = "cat /etc/hosts"
interval = "60s"
type = "local.filesystem.file-changed.etc-hosts"
```

Duration strings (`loopInterval`, `defaultTTL`, `directoryTTL`, `pruneInterval`, `warnAfter`, `killAfter`, `configReloadInterval`, connector `interval`) accept integer or decimal values with unit suffixes: `ns`, `us` (or `µs`), `ms`, `s`, `m`, `h`, `d` (= 24h), `w` (= 7d). Compound forms like `"1h30m"` are allowed. No `y` (calendar-dependent).

**Defaults.**

| Section | Key | Default |
|---------|-----|---------|
| `[server]` | `port` | `47666` |
| `[server]` | `loopInterval` | `"3s"` |
| `[server]` | `backoffFactor` | `1.0` |
| `[server]` | `maxEventsPerDelivery` | `50` |
| `[server]` | `configReloadInterval` | `"30s"` |
| `[server]` | `connectorTickInterval` | `"1s"` |
| `[server]` | `connectorShutdownTimeout` | `"5s"` |
| `[retention]` | `defaultTTL` | `"48h"` |
| `[retention]` | `directoryTTL` | `"30d"` |
| `[retention]` | `pruneInterval` | `"5m"` |
| `[watchdog]` | `warnAfter` | `"20m"` |
| `[watchdog]` | `killAfter` | `"30m"` |

**Config load validation.** At load time, each `[[subscriptions]]` pattern is validated against the type/pattern grammar (Section on Event Types); each entry's `directory` must be a non-empty string, must resolve to an existing directory on disk, and is normalized (absolute, symlinks resolved, trailing slash removed) before storage; each `[[connectors]]` entry's `type` is validated against the type grammar and `name` against `^[a-zA-Z0-9-]+$`; `name`s must be unique; `warnAfter < killAfter` (otherwise the warning never fires). Any invalid entry fails the entire config load — the server either refuses to start (cold boot) or retains the previous valid config and logs the error (hot reload). No partial loads.

Config-defined subscriptions route by directory. When an event matches a pattern, the directory named on that `[[subscriptions]]` entry receives it. The same pattern may appear in multiple entries with different directories — each is independent and the fan-out is per-directory.

Subscriptions are **config-only.** There is no runtime `subscribe` / `unsubscribe` API. To add or remove a routing rule, edit `config.toml` — the change takes effect within `configReloadInterval`. For point-to-point messages that don't fit a pattern (pokes, one-shot instructions, orchestrator handoffs), use the **task queue** (`enqueue_task`) instead of a synthetic subscription — see R7 #5 in DECISIONS.md.

### Config validation

On load (and on every reload), the server validates the config before accepting it. Invalid configs are rejected atomically — the server continues running against the previously-valid config, and the failure is surfaced via a `service.unguibus.config-invalid` event with the validation error in `data`.

Required validations include, at minimum:

- **Watchdog thresholds.** `warnAfter < killAfter`. A `warnAfter` equal to or greater than `killAfter` is a logic error that silently suppresses warnings forever; the server rejects the config rather than limping along with a nonsensical watchdog configuration.
- **Duration grammar.** Every duration field (`warnAfter`, `killAfter`, `[[connectors]].interval`, `[[connectors]].timeout`, `[retention].*`) parses under the shared duration grammar (`<integer>(ms|s|m|h|d|w)`). Ungrammatical values are rejected, not silently coerced.
- **Name and pattern grammar.** `[[connectors]].name`, event-type patterns in `[[subscriptions]].pattern`, and the reserved `service.unguibus.*` prefix are validated per §Event Type Convention.
- **Subscription directory.** Every `[[subscriptions]]` entry MUST carry a `directory` field resolving to an existing directory on disk. Missing, empty, or non-existent paths fail config load — a subscription to a directory that doesn't exist has no meaningful routing target, and silently dropping it would hide a typo.
- **Port conflicts.** If the configured `port` is already in use, bind failure surfaces immediately rather than via a silent retry loop.
- **Spawn containment knobs.** `maxConcurrentSpawns` and `spawnFailureThreshold` MUST be positive integers; `fastExitThresholdMs` MUST be a non-negative duration. Zero or negative `maxConcurrentSpawns` would disable the agent loop entirely (no session can ever spawn); zero `spawnFailureThreshold` would publish `service.unguibus.spawn-failed.<id>` on the very first failure with no tolerance for transient errors. Neither is a shipping default, and both are easy to typo into — validation catches them at load.

Validation MUST run in Phase 1. A server that accepts a config with `warnAfter >= killAfter` is not in a shipping state — the watchdog is silently disabled with no operator signal.

### Config reload

The server polls `config.toml`'s mtime every `configReloadInterval` (default 30s). If it has changed, the new config is parsed and diffed against the in-memory version:
- **Directory subscriptions** — added/removed `[[subscriptions]]` entries take effect on the next agent loop cache refresh; the reload sets `dirty` so the loop picks up immediately. Adding a subscription for a previously-unseen directory creates its row with `lastUpdated = now`, so the directory only receives events published *after* the subscription takes effect (no retroactive backfill from the archive)
- **Connectors** — matched by `name`; added connectors start running, removed connectors stop after in-flight runs finish and their state row is deleted, changed `command`/`interval`/`type` apply on the next tick (stateful hash is preserved so an in-place edit doesn't force a first-run reset). Renaming a connector (changing `name`) is treated as delete+add — the old state row is deleted and the new name starts fresh, so the first run after the rename emits no event even if the command output is identical.
- **Durations** (`loopInterval`, `defaultTTL`, `directoryTTL`, `pruneInterval`, `warnAfter`, `killAfter`, `configReloadInterval` itself) — hot-applied
- **Scalar settings** (`backoffFactor`, `maxEventsPerDelivery`) — hot-applied
- **`port`** — change requires a server restart; the reloader logs a warning and keeps the current port

If the new config fails to parse or fails validation, the server logs the error and retains the previous valid config.

---

## Components

### Agent Loop

The core of unguibus. Runs continuously with adaptive pacing.

**The agent loop is load-bearing, required, and non-deferrable. Every other component — connectors, subscriptions, hooks, the REST API, the console — exists to feed or observe this loop.** Without the loop running, the system is a passive event log with no automation: events pile up in queues, terminated sessions are never respawned, and the entire event-driven chain (`designs change → connector → session fires → session reacts`) is broken end-to-end. Headless operation is impossible without the loop; interactive operation merely *masks* its absence because a human is doing the respawning by hand.

**An unguibus server that serves HTTP, accepts events, runs connectors, and reconciles hooks but does not run the agent loop is not a functional unguibus server.** It is a half-server that will appear healthy on every introspection endpoint (`/queues`, `/connectors`, `/subscriptions` will all return plausible data) while silently failing its single most important responsibility. `/agent-status` is the only endpoint that reveals the failure: `lastLoopTime: null` and `recentCadenceMs: 0` are **diagnostic red flags, not acceptable placeholder values**. Any release that ships with those values stubbed is a bug, not an intentional deferral.

**Phase 1 MUST include the agent loop.** Shipping REST + connectors + hooks + introspection without the loop produces a system that passes its unit tests, serves its API, and accomplishes nothing. Implementation order: the loop is the first feature slice after the repo skeleton, not the last. If a project maintainer is tempted to defer it for "more visible" work, stop — nothing downstream of the loop delivers value without it.

**State:**
- `lastLoopTime` — timestamp of the last loop execution
- `dirty` — boolean, set to `true` by any mutation (`publish_event`, `subscribe`, `unsubscribe`); signals the loop to wake and refresh cache
- In-memory cache of subscriptions and directory state — refreshed only when `dirty` is observed, so the cache is a materialized view of DB state at the last mutation. No TTL.

**Loop:**

1. Compute threshold:
   - If `dirty`: `lastLoopTime + backoff`
   - If not dirty: `lastLoopTime + loopInterval + backoff`
   - If `now < threshold` → **continue** (spin on cheap comparison, yielding to Bun's event loop each iteration — `backoff` (step 7) is what regulates CPU under load; no artificial floor)
2. Observe `wasDirty = dirty`, then `dirty = false`, `lastLoopTime = now`, record `startTime = now` (read-then-clear runs synchronously on Bun's single-threaded event loop; no race with HTTP mutation handlers)
3. If `wasDirty`: refresh in-memory cache from DB
4. Build a set of **directories** with pending work. Sets naturally deduplicate, so a directory matched by multiple subscriptions appears only once:
   - For each config-defined `[[subscriptions]]` entry: check for events matching the pattern since the directory's `lastUpdated` → add to set
   - For each directory with undelivered tasks in `directory_tasks` (`deliveredAt IS NULL`): add to set (R7 #5)
5. For each directory in the set:
   - `pid` alive → **skip** (active session running in that cwd — hooks handle delivery)
   - `spawnBackoffUntil > now` → **skip** (in backoff after prior failures — see Spawn Failures below)
   - Set `pendingLastUpdated = now`
   - Query events matching the directory's subscriptions since `lastUpdated`, filtering out self-events (`source = "urn:unguibus:hook:<cwd-encoded>"`) — same rule as `get_pending_events` / `claim_pending_events`
   - Decide the spawn command by checking for a prior session: if `~/.claude/projects/<cwd-encoded>/` contains at least one `*.jsonl` transcript, use `claude --dangerously-skip-permissions --continue -p "<events>"`; otherwise use `claude --dangerously-skip-permissions -p "<events>"` (creates a fresh session in the cwd). Either way, spawn with `cwd = <directory>` so Claude sees the correct project context (subject to the concurrency cap and in-memory spawn lock — see **Spawn storm containment** below). **`--dangerously-skip-permissions` is required, not optional:** loop-spawned sessions run in `-p` non-interactive mode and cannot answer permission prompts; without the flag, any bash rule that asks for approval (including `curl http://127.0.0.1:47666/…` against unguibus itself) silently fails and the agent flails. The loop spawns trusted local automation against the user's own machine — the same trust boundary unguibus already sits inside. Sandboxing should come from the cwd restriction and from the spawned agent's own judgment, not from permission prompts a non-interactive process cannot answer.
   - On success: store `pid` in DB, reset `spawnFailures = 0`, clear `spawnBackoffUntil`
   - On failure *or* fast-exit (see below): clear `pendingLastUpdated`, increment `spawnFailures`, set `spawnBackoffUntil = now + 2^spawnFailures seconds` (capped at 1h); if `spawnFailures` crosses the threshold (default 3), publish `service.unguibus.spawn-failed.<cwd-encoded>` with the error details
6. Run watchdog checks (see Watchdog below)
7. `backoff = (now - startTime) * len(set) * backoffFactor`
8. Go to 1

Connectors run independently on their own timers (see Connectors below) and wake the loop via `dirty` when they publish.

**On any mutation** (`publish_event`, `enqueue_task`, config hot-reload of `[[subscriptions]]`): set `dirty = true` — the loop skips the idle interval on its next spin, refreshes its cache, and fires as soon as backoff clears.

**Watermark semantics:** `lastUpdated` is a directory-level watermark over *all events past the directory*, not per-subscription. A directory that adds a new subscription mid-turn will not retroactively receive events that predate the watermark — even if those events would now match the new subscription. To inspect history, call `query_events` explicitly.

Events are delivered in ingestion order (ascending by `publishedAt`), capped at `maxEventsPerDelivery`. If more events are pending, `pendingLastUpdated` is set to the greatest representable instant strictly less than the (N+1)th event's `publishedAt` so the remainder is picked up on the next cycle. Display shows `time` (the occurrence time) to the session.

Events are formatted identically regardless of delivery path — the same text is used as the prompt argument for the loop's `claude -p` / `claude --continue -p` spawn and returned as `additionalContext` by delivery hooks. The header pluralizes: `"1 new event"` / `"N new events"`. The `data` block is rendered as YAML-style indent (two spaces per nesting level; arrays as `- item` entries) so arbitrary-depth payloads render cleanly.

```
────────────────────────────────────────
2 new events
────────────────────────────────────────

from: urn:unguibus:connector:gh-designs-commits
type: service.github.pr-updated.unguibus.designs.104
when: 5 min ago (Apr 11, 2:30 PM PDT)

  action: synchronize
  pr: 104

────────────────────────────────────────

from: https://hooks.slack.com/webhook/abc123
type: service.slack.message-posted.general
when: 2 min ago (Apr 11, 2:33 PM PDT)

  channel: general
  user: alice
  text: deploy looks good

────────────────────────────────────────
```

#### Spawn storm containment

The loop's contract — "for each directory with pending events, spawn `claude --continue`" — is correct in the steady state but pathological under several real failure modes. A rate-limited account returns `claude` processes that exit in milliseconds. A misconfigured environment (missing binary, broken hook, wrong permissions) produces the same shape. A single event matched by multiple subscribed directories fans out to N parallel spawns. A third-party hook in `~/.claude/settings.json` that itself invokes `claude` can amplify every spawn into a cascade. Any of these can turn the loop from "useful automation" into "fork bomb against the local machine" within seconds — the loop is designed to wake on `dirty`, and "a spawn just exited and its watermark didn't advance" looks, from the loop's point of view, exactly like "this directory has pending events, spawn it again."

A concrete incident: during Phase 1 iteration a rate-limited directory spawned, exited in under a second with events un-consumed, got re-selected on the immediately-following loop pass, and repeated — the `2^spawnFailures` backoff never engaged because the failure signal was "process exited 0 after doing no work," which the loop treated as success. Several directories with overlapping subscriptions entered this state simultaneously; within minutes the machine had hundreds of `claude` processes contending for CPU and memory. The loop was doing exactly what the design said it should. The design was wrong.

The containment contract has four parts. All four are **Phase 1 required**; omitting any of them reintroduces the failure mode.

**1. Fast-exit counts as a spawn failure.** A `claude` process spawned by the loop that exits in under `fastExitThreshold` (default `5s`) MUST be classified as a spawn failure regardless of its exit code, because no useful work happened and no hook had time to fire. This increments `spawnFailures` and engages the exponential backoff, exactly as a nonzero-exit failure does. Without this, rate-limited or misconfigured directories respawn on every loop pass — the backoff never trips because every spawn "succeeds" from the OS's point of view.

**2. Global concurrency cap.** At most `maxConcurrentSpawns` (default `4`) loop-spawned `claude` processes MAY be in-flight across the entire server at any moment. When step 5 of the loop encounters a directory it would otherwise spawn but the cap is reached, that directory is **deferred** — left in its pending state, picked up on a subsequent loop pass. The cap MUST be enforced against the server's own in-memory count of active spawns, not by querying the OS process table. A small default is deliberate: humans running `claude` alongside unguibus share the local Anthropic rate-limit bucket, and a server happily spawning 20 parallel agents guarantees they all rate-limit together. `maxConcurrentSpawns` is configurable for operators who know their budget; the default protects a developer laptop.

**3. In-memory spawn lock per directory.** A directory MUST NOT be selected for spawn while another spawn attempt for that same cwd is already in flight — even if the DB `pid` column is momentarily null (it is null between "loop decided to spawn" and "spawn succeeded, pid recorded"). The loop holds an in-memory set of directories-currently-being-spawned. A directory is added to the set at the instant the loop commits to spawning it, and removed on both success and failure paths. This closes the race window where two loop ticks could both observe `pid = null` for the same directory and both call `Bun.spawn` — a window that is short but real, and that scales in likelihood with concurrency cap headroom and with spawn latency. The DB `pid` column remains the durable record; the in-memory lock is the tight-window guard.

**4. External hook amplification is called out, not contained.** Non-unguibus hooks registered in `~/.claude/settings.json` that themselves invoke `claude` (for any reason — productivity helpers, logging wrappers, other orchestrators) multiply every unguibus spawn by some unknown factor. unguibus makes **no claim of containment over third-party hooks** — the concurrency cap governs spawns unguibus initiates, not spawns those spawned processes transitively initiate. Operators running unguibus SHOULD audit their `settings.json` before enabling the server; the install flow (`unguibus install`) SHOULD surface a warning if it detects hook entries it did not itself register.

These four together give the invariant: **under any load and any failure mode, the number of simultaneously-running loop-spawned `claude` processes is bounded above by `maxConcurrentSpawns`, and a directory that cannot make progress engages exponential backoff within one loop pass rather than respawning indefinitely.**

Config knobs (all under `[agent-loop]`):
- `fastExitThreshold` (default `5s`) — spawns that exit faster count as failures.
- `maxConcurrentSpawns` (default `4`) — global cap on in-flight spawns.
- `spawnFailureThreshold` (default `3`) — failures before `service.unguibus.spawn-failed.<id>` publishes (pre-existing; grouped here because it belongs to the same story).

#### Startup pid reconciliation

On server start, unguibus scans all directory rows with a non-null `pid` and verifies each:
1. Is the pid still alive?
2. Does its process name match `claude` (via `/proc/<pid>/comm` on Linux, `ps -p <pid> -o comm=` on macOS, equivalent Win32 API on Windows)?

The name check compares the basename (path-stripped) against `claude`. Note that if `claude` is installed as a Node/Bun script, the process name may show as `node` or `bun` rather than `claude`; in that environment the name check is weaker than advertised and the check falls back to "alive pid is trusted" — pid recycling into an unrelated `node`/`bun` process would not be caught, but this is a narrow window across unguibus restarts.

If both hold, the pid is left in place — the spawn is still running under its previous identity. If either fails (dead pid, or recycled to an unrelated process), the row's `pid`, `pendingLastUpdated`, and `pendingWarning` are cleared. Events re-deliver on the next loop pass. This guards against pid recycling across restarts.

#### Directory Takeover

If a `SessionStart` fires from a cwd that already has a live `pid` in the DB (i.e. a different process is already registered as the active session in that directory):

1. Kill the existing process: send SIGTERM, wait up to 2s for exit, then SIGKILL if still alive (Windows uses `TerminateProcess`, which is unconditional — the grace period is a no-op there)
2. Store the new `pid` (from `process.ppid` in the hook's Bun script) and update `lastKnownSessionId` to the incoming `session_id`
3. Clear `pendingLastUpdated`, `pendingWarning`, `spawnFailures`, and `spawnBackoffUntil` — the new session is a fresh start; stale pre-takeover state must not affect it

The user's session takes over. When it fires `SessionEnd`, the loop picks the directory back up normally.

**Correctness hazard.** The explicit "old pid exists → kill it → take over" branch is load-bearing, not an optimization. If a new `SessionStart` arrives and the code merely idempotently compares pids without killing the old process, two `claude` processes end up advancing the same directory's watermark: both fire hooks, both receive deliveries. The resulting interleaving corrupts `lastUpdated` bookkeeping and duplicates event delivery — a silent data hazard, not a visible crash. The kill-then-take-over sequence is how the design guarantees single-writer semantics per directory. Phase 1 MUST implement this branch explicitly; relying on "the pids happen to match" is not the contract.

**Note on forked sessions.** `claude --fork-session` produces a new `session_id` but stays in the same cwd. Under directory-keyed routing, a fork is automatically the same routing target as its parent — no special handling is needed. The fork's `SessionStart` fires the takeover branch above if the parent is still running, or just registers cleanly if not. This replaces the earlier (session-id-keyed) carve-out that treated forks as brand-new identities.

#### Watchdog

Spawned `claude` processes can hang indefinitely (network wedge, stuck tool, infinite loop). Without intervention, `pid` stays live in DB, the loop skips the directory, and events pile up forever.

Each directory tracks `lastHookTime` — updated whenever *any* lifecycle hook fires from that cwd. Two thresholds from `[watchdog]` config:

- **`warnAfter`** (default `20m`) — when `now - lastHookTime > warnAfter` and no warning has been issued yet, set a `pendingWarning` flag on the directory row. The next delivery hook (SessionStart, UserPromptSubmit, PreToolUse, Notification) reads the flag and prepends the warning to its `additionalContext`:

  > ⚠️ This session has been idle for 20 minutes and will be terminated in 10 minutes unless activity resumes.

  The hook firing updates `lastHookTime` and cancels the kill — the warning's own delivery counts as activity. The flag is cleared server-side inside `claim_pending_events` as part of the same atomic unit as the watermark advance, so a hook crash after the claim drops the warning silently — the same known-loss window we already accept for events (see Failure handling).

- **`killAfter`** (default `30m`) — when `now - lastHookTime > killAfter`, kill the `pid`, clear `pid` and `pendingLastUpdated` in DB, reset warning state. The loop respawns the directory normally on its next pass if events are still pending.

Watchdog checks run as part of the main loop (step 6).

**Caveat:** a truly hung process won't fire hooks, so the warning won't be delivered to *it* — delivery depends on the next hook firing. The warning is a courtesy to slow-but-alive sessions; `killAfter` is the backstop and does not require warning delivery.

**Phase 1 requirement.** The watchdog is **required**, not optional, and ships in Phase 1 alongside the agent loop. Without it, a single wedged `claude` process permanently captures a directory — `pid` stays live in DB, the loop skips the directory, events pile up forever, and only a manual kill recovers. That failure mode silently degrades the entire server over time. Since the watchdog runs as loop step 6, it cannot be "added later" — the loop and the watchdog ship together, or the server is not a shipping state.

### Connectors

Built-in change-detection system. Each connector polls a shell command on a schedule, hashes the output, and publishes a CloudEvent when the hash changes. Turns any command into an event source — file system state, API responses, build artifacts, etc.

Connector config lives in the main config file (see `[[connectors]]` above). Each entry defines:
- **name** — unique identifier for this connector (required). Used as the stable key for state rows and as the suffix in `service.unguibus.connector-failed.<name>` events. Must match `^[a-zA-Z0-9-]+$` so it's a valid single event-type segment. Names must be unique across all connectors in the config; duplicates fail config load.
- **command** — the shell command to run
- **interval** — how often to run it (e.g. `30s`, `5m`)
- **timeout** — (optional, default `30s`) per-run command timeout; exceeding it kills the process and counts as a failure
- **type** — the CloudEvent type to emit on change
- **source** — (optional) CloudEvents `source` field, defaults to `"urn:unguibus:connector:<name>"`

Previous output hashes (SHA-256 over stdout bytes only; stderr and exit code are not part of the hash input) are stored in the main SQLite database (one row per connector, keyed by `name`). Changing the hash algorithm in a future version invalidates all stored hashes — every connector's next run is treated as a first run and emits no event. On first run with no previous hash, no event is emitted. When a connector is removed from config, its state row is deleted; re-adding a connector with the same `name` later is treated as a fresh start (next run = first run, no event).

Connector-emitted events carry a minimal payload — the fact of change, not the content. `data` shape:

```json
{"hash": "<new-hex-hash>", "previousHash": "<old-hex-hash>", "at": "<iso8601>"}
```

The command output itself is deliberately excluded (size, secrets, noise); subscribers that need it should re-run the command or query the underlying source.

Connectors run in their own dedicated loop (separate from the agent loop), using the same timestamp-driven pattern. Each iteration:

1. For each connector: if `now ≥ lastRunTime + interval`, run the command asynchronously
2. When a run completes: hash stdout, compare to the stored hash, publish an event via `publish_event` if changed, update `lastRunTime`
3. Sleep for `connectorTickInterval` (default `1s`, configurable under `[server]`) and repeat — this is the polling resolution for "is any connector due?", not the run frequency

This avoids `setInterval`'s fragility around config reloads, long-running commands, and graceful restart — if the process restarts, the loop just picks up from `lastRunTime` on disk. `publish_event` still sets the agent loop's `dirty` flag so matching subscriptions fire immediately.

On shutdown (SIGTERM/SIGINT): stop scheduling new runs, wait for in-flight commands (bounded by `connectorShutdownTimeout`, default `5s`, configurable under `[server]`), then exit.

**Command failure handling.** A connector run fails if the command exits non-zero OR exceeds its `timeout` (default `30s`, killed on timeout). On failure, its output is not hashed, the stored hash is unchanged, and no event is emitted. `lastRunTime` still advances so the next attempt waits the full interval — this prevents a broken command from hot-looping. After N consecutive failures (default 3), unguibus publishes `service.unguibus.connector-failed.<connectorName>` with the exit code and the last 4KB of stderr (truncated to bound event size) so the breakage surfaces — matching sessions can react (alert a human, retry manually, etc.). The failure counter resets on the next successful run.

**Note:** Connector commands are shell commands and may be platform-specific. Cross-platform configs should use commands available on all target platforms (e.g. `gh`, `curl`, `bun` scripts).

### Actions

The core operations. REST API and MCP server are parallel thin wrappers over the same internal service layer (where the actual logic lives). The CLI is a thin wrapper over the REST API. No action goes through MCP to reach the internal layer — MCP is its own entry point.

- **publish_event(source, type, data, [time], [id])** — emit an event into the log. Server generates `id`, `time`, `specversion`, and `datacontenttype` if not provided. Caller-provided `id` is treated as an idempotency key: re-publishing with an existing `id` returns the original event unchanged. The service-layer action returns a tagged result `{event, created: bool}` so callers (REST handler, MCP handler) can distinguish first publish from idempotent repeat and map to the right response (REST: 201 vs 200).
- **query_events([type], [source], [since], [until], [limit], [offset], [order])** — read event history with filters. `type` supports wildcards (same matching as subscriptions). Results are ordered by `(publishedAt, id)` — `id` breaks ties since `publishedAt` is not guaranteed unique, which makes cursor pagination via `since`/`until` stable. `order` is `asc` or `desc` (default `desc` — newest first). `offset` is supported for small browsing but is O(N) — for large result sets or deep pagination, use `since`/`until` as cursors.
- **get_pending_events(directory, [since])** — resolve the directory's config-declared subscriptions (`[[subscriptions]]` with `directory = <this cwd>`; R7 #5), return matching events. Default `since` = `max(lastUpdated, pendingLastUpdated)`. Self-events are filtered out: events with `source = "urn:unguibus:hook:<cwd-encoded>"` are never delivered to the originating directory (prevents lifecycle-event feedback loops). No cap on the result size — this is the introspection/admin path and returns every matching event. Pure read, no side effects.
- **claim_pending_events(directory)** — atomic resolve-and-claim used by delivery hooks. Selects the same events `get_pending_events` would (since `max(lastUpdated, pendingLastUpdated)`, with self-events filtered), capped at `maxEventsPerDelivery` because this is the delivery path, AND atomically advances `pendingLastUpdated` to the last returned event's `publishedAt` (or the greatest representable instant strictly less than the (N+1)th event's `publishedAt` if the cap trims the set). The action returns the structured events array; formatting the pretty-format text is the REST hook endpoint's job, not the service layer's — that keeps the formatter out of the action and lets other callers get raw events. Eliminates the race between a hook fetching events and setting the watermark. The loop uses its own internal resolver with `since = lastUpdated` and does not call either of these actions.
- **enqueue_task(directory, queueName, text, [sender])** — enqueue a point-to-point task to one of a cwd's named queues. Validates `directory` (absolute path, exists on disk, normalized) and `queueName` (`^[a-z][a-z0-9_]*$`, max 64 chars). Writes a row to `directory_tasks` with `queueName`, `text`, optional `sender` (free-form attribution string for observability), and `enqueuedAt = now`; `deliveredAt` is null until the loop drains it. Sets the `dirty` flag so the loop wakes on next tick. Queues are created implicitly on first enqueue — there is no separate "create queue" action. This is the **general-purpose signaling channel** for pokes, one-shot instructions, operator announcements, and orchestrator→worker handoffs — any message whose recipient is a specific cwd and whose content is caller-authored. Routes through the agent loop (inheriting spawn-storm containment); visible in `/queues` as a per-queue row; attributes `sender` for audit. Callers SHOULD prefer this over spawning `claude` directly. See [R7 #5 in DECISIONS.md](./DECISIONS.md).
- **list_tasks(directory, [queueName])** — list undelivered tasks for a directory (ordered by `enqueuedAt` ascending). When `queueName` is omitted, returns tasks across all queues for the cwd with each row carrying its `queueName`; when supplied, scopes to one queue. Returns `[{id, queueName, text, sender, enqueuedAt}, ...]`.
- **cancel_task(directory, id)** — delete an undelivered task by id (queue is implied). Idempotent: cancelling an already-delivered or non-existent task is a no-op.
- **send_user_message(directory, text, [sender])** (sugar) — CLI- and MCP-level sugar over `enqueue_task(directory, "user_message", text, sender?)`. The queue name was previously `system_message` (R7 #5); renamed in R7 #8 so the receiving agent reads the delivered text as user-voiced directive rather than passive context. There is no separate service-layer action or REST route — the sugar is resolved client-side (CLI flag translation, MCP tool body) into an `enqueue_task` call targeting the `user_message` queue.

All actions are single-item — no batch variants (`publish_events`, `unsubscribe_all`, etc.). Clients that need batch semantics loop. This keeps the action surface minimal and avoids batch-vs-single-item ambiguity across REST/MCP/CLI.

The MCP server and CLI are admin interfaces — not coupled to any particular session. When an action needs a directory, it's passed explicitly as a parameter; the CLI defaults to `$PWD` when the caller omits it.

**Declare-before-spawn pattern.** Subscriptions are config-only (R7 #5): to route a pattern to a cwd, an operator edits `config.toml` and adds a `[[subscriptions]]` entry with `pattern = "…"` and `directory = "<absolute path>"`. The directory need not exist yet on disk, and no `claude` session has to have ever run there. The config poller (~30s) picks up the change, and the next matching event triggers spawn: `claude --continue` if a prior transcript exists in the cwd, plain `claude -p` otherwise. The durable identity is the directory path plus the pattern declared in config; nothing needs provisioning at runtime. For point-to-point messaging where routing-by-pattern doesn't apply, use `enqueue_task` — tasks bypass subscriptions entirely and deliver directly to the target cwd's inbox.

#### REST API

Base URL: `http://127.0.0.1:47666`

`POST /events` returns `201 Created` with the full event body (including server-assigned `id`, `time`, `publishedAt`) on first publish, or `200 OK` with the existing event body if the caller-supplied `id` already exists (idempotent). All other mutation endpoints return `204 No Content` on success; callers re-`GET` if they want the updated state. `GET` endpoints return `200` with a JSON body.

**Content-type.** POST bodies must be `Content-Type: application/json`; a mismatched or missing content-type returns `415 Unsupported Media Type`. Request bodies are capped at 1 MiB — larger bodies return `413 Payload Too Large`.

**Errors.** Error responses use `{"error": "<code>", "message": "<human-readable>"}` with a 4xx/5xx status. Validation failures (invalid pattern, invalid type, reserved namespace, non-default `specversion`/`datacontenttype`) return `400`. URL path params with special characters (e.g. a pattern containing `*` or `.`) must be URL-encoded on `DELETE`.

**Directory as query parameter (R7 #9).** Endpoints that target a cwd take `?directory=<absolute-path>` as a query parameter, not as a URL-encoded path segment. The server normalizes on receipt. Rationale: `%2F` in path segments is handled inconsistently by proxies, load-balancers, and standard-library URL parsers (many decode it back to `/` before routing), and curl-at-the-terminal debugging with an encoded path is awkward. Query strings dodge both problems. `directory` is always absolute and must exist; `queueName`, task `id`, and hook-name stay in the path because they are short, opaque, and stable.

**Request body shapes:**
- `POST /events` — CloudEvents structured-mode JSON: `{"source": "<uri>", "type": "<string>", "data": {...}, "id": "<string>"?, "time": "<iso8601>"?}`. Server fills in `specversion`, `datacontenttype`, `publishedAt`, and any omitted `id`/`time`.
- `POST /queues/:queueName/tasks?directory=<path>` — `{"text": "<string>", "sender": "<string>"?}` (R7 #5, R7 #9). Enqueues a task to the named queue in the target cwd's inbox; returns `201` with `{"id": <n>, "queueName": "<string>", "enqueuedAt": "<iso8601>"}`. `queueName` must match `^[a-z][a-z0-9_]*$` (max 64 chars).
- `POST /hooks/:hookName` — the hook's stdin JSON, which includes both `session_id` and `cwd` per Claude Code's hook contract. The server routes by `cwd`; `session_id` is carried in the published lifecycle event's `data` and recorded in `lastKnownSessionId` but does not drive delivery.

**Response shapes (GET):**
- `GET /events`, `GET /events/pending?directory=<path>` — `{"events": [<event>, ...]}` (object wrapping an array, not a bare array, so future metadata can be added without a breaking change).
- `GET /tasks?directory=<path>` (all queues) and `GET /queues/:queueName/tasks?directory=<path>` (single queue) — `{"tasks": [{"id": <n>, "queueName": "<string>", "text": "<string>", "sender": "<string>"?, "enqueuedAt": "<iso8601>", "deliveredAt": "<iso8601>"?}, ...]}` (ascending by `enqueuedAt`).

**Response shapes (claim/hook split):**
- `POST /events/pending/claim?directory=<path>` returns structured events: `{"events": [<event>, ...]}`. No pre-formatted text — callers that want the pretty-format render it themselves.
- `POST /hooks/:hookName` (delivery hooks only) returns `{"additionalContext": "<pretty-formatted text>"}`. The pretty-formatter lives in the hook endpoint so only delivery hooks incur that work.

| Method | Route | Action |
|--------|-------|--------|
| `GET` | `/` | Health check — returns `{"status": "ok", "version": "<semver>", "uptimeSeconds": <n>}`. `version` is read from `package.json` at build time. |
| `POST` | `/events` | `publish_event` |
| `GET` | `/events?type=&source=&since=&until=&limit=&offset=&order=` | `query_events` (all query params optional; match the action signature) |
| `GET` | `/events/pending?directory=<path>&since=<iso8601>` | `get_pending_events` (`since` optional) |
| `POST` | `/events/pending/claim?directory=<path>` | `claim_pending_events` (returns structured events; no pretty-format text) |
| `POST` | `/hooks/:hookName` | Combined hook endpoint — receives the hook's stdin JSON (including `session_id` and `cwd`), routes by `cwd`, publishes the lifecycle event, updates `lastHookTime` and `lastKnownSessionId`, and for delivery hooks (`SessionStart`, `UserPromptSubmit`, `PreToolUse`, `Notification`) also calls `claim_pending_events` and formats the pretty-format text. Delivery hooks get `200 {"additionalContext": "..."}`; non-delivery hooks get `204`. |
| `POST` | `/queues/:queueName/tasks?directory=<path>` | `enqueue_task` — body `{"text": "<string>", "sender": "<string>"?}`; returns `201 {"id": <n>, "queueName": "<string>", "enqueuedAt": "<iso8601>"}`. (R7 #5, R7 #9) |
| `GET` | `/tasks?directory=<path>` | `list_tasks(directory)` — returns undelivered tasks across all queues for the cwd, each row with its `queueName`. (R7 #5, R7 #9) |
| `GET` | `/queues/:queueName/tasks?directory=<path>` | `list_tasks(directory, queueName)` — scoped to one queue. (R7 #5, R7 #9) |
| `DELETE` | `/tasks/:id?directory=<path>` | `cancel_task` — removes an undelivered task by id (queue inferred). Returns `204`, or `404` if already delivered or unknown. (R7 #5, R7 #9) |
| `GET` | `/queues` | Read-only introspection: per-subscription pending-event counts and oldest-pending timestamps. Consumed by `@unguibus/console`. |
| `GET` | `/connectors` | Read-only introspection: configured connectors with `lastRunTime`, last exit code, `consecutiveFailures`, `backoffUntil`. Consumed by `@unguibus/console`. |
| `GET` | `/subscriptions` | Read-only introspection: all config-defined subscriptions (pattern → directory), with each directory's watermark. Subscriptions are config-only (R7 #5); this endpoint reflects what `[[subscriptions]]` declares in `config.toml`. Consumed by `@unguibus/console`. |
| `GET` | `/agent-status` | Read-only introspection: agent loop state — `{"state": "idle" \| "running", "currentDirectory": "<path>"?, "dirty": <bool>, "lastLoopTime": "<iso8601>", "recentCadenceMs": <n>, "spawn": {"inFlight": <n>, "cap": <n>, "deferredLastTick": <n>}}`. Consumed by `@unguibus/console`. |

The four `/queues`, `/connectors`, `/subscriptions`, `/agent-status` endpoints are strictly observational. They read cached / aggregated state the server already maintains and never mutate. They are exposed on the same port as the rest of the REST API — the console is a local-only consumer, same trust boundary as other API callers.

**Spawn-containment observability (nice-to-have).** The `spawn` sub-object in `/agent-status` surfaces the counters maintained by §Components/Agent Loop/Spawn storm containment: `inFlight` is the current size of the in-memory spawn lock set, `cap` is the effective `maxConcurrentSpawns` at load-time (so operators can read the active config without parsing TOML), and `deferredLastTick` is the number of sessions skipped in the most recent loop pass because the cap was already saturated. The console's Agent view renders these as "N/M spawns in flight — X deferred this tick"; when `deferredLastTick` is non-zero for multiple consecutive ticks, it's the operator signal that `maxConcurrentSpawns` may be too low for the workload (or that something is holding spawn slots open — a hung `claude` the watchdog hasn't yet killed). This is a diagnostic affordance, not a functional requirement: the containment works whether or not the counters are exposed; the counters just make it visible.

#### MCP Server

Stdio-based MCP server, spawned by Claude as a Bun script that translates tool calls into HTTP requests to the running unguibus server. Registered via `claude mcp add unguibus -- bun /path/to/unguibus/mcp.ts`.

Tool names map directly to actions:

`publish_event`, `query_events`, `get_pending_events`, `claim_pending_events`, `enqueue_task`, `list_tasks`, `cancel_task`, `send_user_message` (sugar for `enqueue_task` on the `user_message` queue)

Subscriptions are config-only (R7 #5); there is no `subscribe` / `unsubscribe` / `list_subscriptions` tool. Agents that want to route a new event pattern to a cwd do so by editing `config.toml` (hot-reloaded ~30s).

Each tool's description and parameter schema mirror its action in the Actions section — same names, same types, same semantics.

**Server discovery.** The MCP script reads `config.toml` at startup to find `port` (respecting `$UNGUIBUS_HOME` for the config location) and targets `http://127.0.0.1:<port>`.

**Failure mode.** If the unguibus server is not running or unreachable, MCP tool calls return a structured error: `{"error": "unguibus_unreachable", "message": "unguibus server unreachable at 127.0.0.1:<port> — run the 'unguibus' service or check its status"}`. Claude sees the error as a tool failure and can relay it to the user.

**Phase 1 requirement.** The MCP server is one of three parallel entry points (REST, MCP, CLI); none are optional. MCP is the only path by which a Claude Code session itself can publish events, query the log, or manage its own cwd's subscriptions — without it, agents can participate in unguibus only as passive recipients of hook-delivered events, which defeats the chained-pipeline model described in §Purpose. The MCP script MUST be bundled with the server package and MUST be registerable via a single `claude mcp add unguibus …` invocation that `unguibus install` performs automatically. A Phase 1 server with no MCP registration is not a shipping state.

#### CLI

Binary: `unguibus`

All commands default to human-readable output; pass `--json` for machine-readable JSON (for scripting / `jq` pipelines).

**Server discovery.** Like the MCP script, the CLI reads `config.toml` at startup to find `port` (respecting `$UNGUIBUS_HOME`) and targets `http://127.0.0.1:<port>`.

**Exit codes.** `0` on success; `1` on operation failure (server error, 4xx/5xx HTTP response, server unreachable); `2` on usage error (bad flags, missing required argument).

```
unguibus publish <source> <type> [--data <json>] [--time <iso8601>] [--id <string>]
unguibus query [--type <pattern>] [--source <source>] [--since <time>] [--until <time>] [--limit <n>] [--offset <n>] [--order asc|desc] [--json]
unguibus enqueue-task <queueName> "<text>" [--directory <path>] [--sender <name>]   # enqueue_task (R7 #5); --directory defaults to $PWD
unguibus send-user-message "<text>" [--directory <path>] [--sender <name>]          # sugar: enqueue-task user_message "<text>"
unguibus list-tasks [<queueName>] [--directory <path>] [--json]   # list_tasks (R7 #5); queue optional; --directory defaults to $PWD
unguibus cancel-task <id> [--directory <path>]        # cancel_task (R7 #5); --directory defaults to $PWD
unguibus pending [--directory <path>] [--json]        # --directory defaults to $PWD
unguibus install                      # install hooks + MCP + service unit + agent-context; respects $UNGUIBUS_HOME; idempotent — re-running leaves existing entries in place
unguibus uninstall                    # remove hooks + MCP + service unit + agent-context; respects $UNGUIBUS_HOME
```

The CLI deliberately omits `claim` and the `/hooks/*` endpoints — those are programmatic delivery paths for hook scripts and automation, not human admin surface.

**Phase 1 requirement.** The `unguibus` binary is **required** in Phase 1 and ships as a single-file executable produced by `bun build --compile` (per [processes/tooling.md](../../processes/tooling.md)). Running hooks or the MCP server by invoking `bun path/to/cli/index.ts hook …` is a dev-time workaround, not a shipping state — absolute paths to a developer's source checkout are not portable, they break on repo moves, and they cannot be distributed to other users. The compiled `unguibus` binary is what `unguibus install` writes into hook command paths, the service unit, and the MCP registration. Shipping without a compiled binary means shipping without a working install flow, which means shipping without end-user onboarding.

### Claude Hooks

Hooks serve three purposes: publishing lifecycle events into the log, managing session state, and delivering pending events to active sessions.

All hooks fire in `-p` (print/non-interactive) mode ([confirmed](https://github.com/anthropics/claude-code/issues/27662)). `PermissionRequest` is excluded because it only fires when an interactive permission prompt would appear, and `-p` sessions have none — so it is never reached from unguibus-spawned sessions.

**Warning: `--bare`.** `claude --bare` skips hooks entirely and is unsupported. Sessions launched with `--bare` do not participate in unguibus: no lifecycle events, no watermark advancement, no watchdog signal, no event delivery. unguibus never spawns with `--bare` and users should not either for unguibus-tracked sessions.

**`--name` (display name) is not tracked.** Claude Code's `--name <display-name>` sets a human-readable session name used for display in Claude UIs. unguibus does not read, store, or route on `--name` — the working directory is the routing identity. Display names and directories are orthogonal concerns; they are deliberately not conflated.

**Coexistence with user hooks.** `unguibus install` appends its hooks alongside any existing entries in `~/.claude/settings.json` (matched by command path for idempotency). unguibus hooks are non-blocking (500ms timeout, no stdin modification, no exit-code signaling) so they compose safely with other hooks running in parallel per Claude's hook model. Uninstall removes only entries whose command path resolves to the unguibus hooks directory.

All hooks receive [`session_id` and `cwd` via stdin JSON](https://code.claude.com/docs/en/hooks.md). The server uses `cwd` for routing and records `session_id` in the published lifecycle event and in the directory row's `lastKnownSessionId` field.

**Combined hook endpoint.** Each hook makes a single HTTP call: `POST /hooks/:hookName` with body = the hook's stdin JSON (which includes `cwd`). The server performs all work in one request, in this order: (1) resolve the directory row by normalizing `cwd` (creating the row if the directory has an active subscription but no row yet), (2) update `lastHookTime` and `lastKnownSessionId` (cheap; cancels any pending watchdog kill that would fire mid-request), (3) publish the lifecycle event, (4) for delivery hooks, call `claim_pending_events` (which also clears `pendingWarning` atomically with the watermark advance) and format the pretty text. Delivery hooks get `200 {"additionalContext": "..."}`; non-delivery hooks get `204`. One roundtrip per hook, no matter how much it does.

**Timeout.** All hook HTTP calls use a hard 500ms timeout via `AbortSignal.timeout(500)`. If the server is slow or unreachable, the hook fails silently (see Failure handling) and Claude's turn continues unblocked. The 500ms budget balances "fast enough not to delay Claude's turn" with "enough headroom for a local HTTP roundtrip" — localhost typically resolves in <10ms, so 500ms accommodates GC pauses and transient load without being perceptible to the user.

**Fire-and-forget.** `PostToolUse` has no state side effects and no delivery role, so its hook script dispatches the POST without awaiting the response and returns immediately. The request still uses `AbortSignal.timeout(500)` as a ceiling but the promise is intentionally unawaited; Bun lets it finish in the background where possible, and drops it if the process exits first. All other hooks await (within the 500ms budget) because they either return `additionalContext` (delivery hooks) or commit critical state (`Stop`, `SessionStart`, `SessionEnd`).

#### Lifecycle events

All hooks publish a corresponding event to the log (e.g. `agent.claude.pre-tool-use.<sessionId>`), carrying whatever data the hook received via stdin (including `session_id` and `cwd`). The CloudEvents `source` field is `"urn:unguibus:hook:<cwd-encoded>"` — filterable by prefix for all lifecycle events or by full value for a specific cwd. The type suffix keeps the session id for audit/reporting continuity with individual Claude sessions; the `source` URN is what drives routing filters.

For hooks that are also delivery hooks (`SessionStart`, `UserPromptSubmit`, `PreToolUse`, `Notification`), the lifecycle event is published before `claim_pending_events` runs. The self-event filter (`source = "urn:unguibus:hook:<cwd-encoded>"` for the same cwd) ensures a directory never receives its own lifecycle events in its own delivery context — no feedback loop between a directory's active session and the events it emits by merely being active.

All hooks also update `lastHookTime` for the directory as a side effect — this feeds the watchdog's liveness detection.

Hooks that publish lifecycle events:
- `SessionStart`
- `SessionEnd`
- `Stop`
- `PreToolUse`
- `PostToolUse`
- `Notification`
- `UserPromptSubmit`

#### Session state management

- [`SessionStart`](https://code.claude.com/docs/en/hooks.md) — fires on start and resume; registers `pid` (see pid registration below); triggers directory takeover if a different process is already registered for this cwd
- [`SessionEnd`](https://code.claude.com/docs/en/hooks.md) — fires when session terminates; clears `pid` on the cwd's directory row
- `Stop` — if `pendingLastUpdated` is set on the cwd's row: sets `lastUpdated = pendingLastUpdated`, clears `pendingLastUpdated`. Idempotent: a second `Stop` call (after retry, duplicate fire, etc.) sees `pendingLastUpdated` already clear and is a no-op.

**Pid registration is on every hook, not just `SessionStart`.** The hook CLI script injects `body.ppid = process.ppid` on every dispatch, and the server calls `setSessionPid(directory, ppid)` for any hook whose body carries a numeric `ppid`. `setSessionPid` is idempotent on an unchanged pid and triggers directory takeover only when the stored pid differs from the incoming one, so registering on every hook is safe and cheap. The reason this is every-hook and not `SessionStart`-only: long-lived sessions that predate a server restart (or that started while the server was misbehaving and failed to write pid) would otherwise never recover — `SessionStart` fires once per resume, but `PreToolUse` / `UserPromptSubmit` / `Notification` / `Stop` fire continuously, so the next hook after a server comes online self-heals the pid row. Without this, the agent loop would see `pid=null` for an actually-live session and spawn a shadow `claude --continue -p "<events>"` that steals pending events from the real session.

**Interaction between loop-spawn delivery and SessionStart delivery.** When the agent loop spawns `claude --continue -p "<events>"` (or `claude -p "<events>"` for a fresh cwd), it has already set `pendingLastUpdated = now` (step 5) before spawning. The child's `SessionStart` is also a delivery hook and calls `claim_pending_events` — but because `claim_pending_events` uses `since = max(lastUpdated, pendingLastUpdated)`, it sees the advanced watermark and finds no new events, returning empty `additionalContext`. The prompt argument is the only delivery path for events the loop had in hand; `SessionStart`'s claim only picks up events that arrived *after* the spawn decision. This avoids double-delivery without special-casing loop-spawned directories.

`process.ppid` works cross-platform in Bun (Linux, macOS, Windows). Requires **Bun >= v1.1.39** — earlier versions [returned `0` on Windows](https://github.com/oven-sh/bun/issues/13924).

#### Event delivery to active sessions

Hooks that support [`additionalContext`](https://code.claude.com/docs/en/hooks.md) (injected as a system reminder Claude sees) double as event delivery points. Each calls `claim_pending_events` which atomically resolves matching events since `max(lastUpdated, pendingLastUpdated)`, formats them, advances `pendingLastUpdated`, and returns the formatted text to be injected as `additionalContext`. The atomic claim eliminates the race between fetching and watermark advance; subsequent hooks in the same turn see the already-advanced watermark and only fetch newer events, preventing double delivery.

Delivery hooks:
- `SessionStart` — delivers events on session start/resume
- `UserPromptSubmit` — delivers events when the user submits a prompt
- `PreToolUse` — delivers events before each tool use
- `Notification` — delivers events on notifications

`PostToolUse` is [documented as supporting `additionalContext` but not implemented](https://github.com/anthropics/claude-code/issues/18427) — can be added as a delivery hook if/when fixed. `Stop` and `SessionEnd` do not support `additionalContext`.

#### Failure handling

All hooks fail silently if the unguibus server is unreachable. The system self-heals:
- `SessionStart` fails → loop may spawn a duplicate → directory takeover resolves it
- `Stop` fails → `lastUpdated` not committed → events re-delivered next cycle (at-least-once)
- `SessionEnd` fails → loop sees dead pid → proceeds normally
- Delivery hooks fail *before* calling `claim_pending_events` → no `additionalContext`, watermark not advanced → events delivered on next hook or next loop cycle

**Known loss window:** if a delivery hook successfully calls `claim_pending_events` (watermark advances) but then crashes before returning `additionalContext` to Claude, those events are lost to that session. The subsequent `Stop` hook commits the advanced watermark and the events never replay. This window is narrow (a hook crash after a successful HTTP response but before the script exits) and the events remain visible via `query_events` for `defaultTTL`. Treated as acceptable at-least-once degradation.

**Rejected alternative: claim + ack.** We considered a two-phase protocol where `claim_pending_events` marks events as "claimed by session X" but does not advance the watermark, leaving that to a follow-up `ack` call once the hook has successfully handed `additionalContext` to Claude. This would close the loss window, but adds a second HTTP roundtrip per delivery hook (doubling the hook-latency budget) and introduces pending-claim state that must be reconciled on crash or timeout. The single-roundtrip design with a narrow, bounded loss window was the better trade for a localhost tool where the events are still introspectable via `query_events` for `defaultTTL`.

---

## Deployment

### Platform coverage

**Phase 1 targets Linux and macOS only.** Both are POSIX and share the bulk of the install/process/path code. Windows is deferred — the path references, service-unit concepts, and process-management primitives in this doc acknowledge Windows, but no Phase 1 code path is gated on `process.platform === 'win32'`.

- **Do not** pre-branch on `process.platform` for Windows-only behavior that doesn't exist yet. YAGNI applies: when Windows parity lands, the implementer then writing it will design the branch with full context. Speculative branches rot.
- **Do** branch between Linux and macOS where they genuinely diverge (service manager, config/data paths, process-name lookup). Both are Phase 1 targets.
- **Do** write platform-neutral code by default where the abstraction is cheap (e.g., `Bun.file`, `path.join`, `os.homedir()`).
- Project README states "Linux and macOS only" so users aren't surprised.

Runs as a background service via Bun. Binds to `127.0.0.1` (IPv4 loopback only) on the configured `port`; IPv6 `::1` is not bound, so requests from `::1` will not reach the server. No authentication required — trust is implicit for the local user.

- **Linux** — systemd user service, unit file at `~/.config/systemd/user/unguibus.service`
- **macOS** — launchd user agent, plist at `~/Library/LaunchAgents/unguibus.plist`
- **Windows** — deferred until Windows parity work begins; planned path is a background process registered via `schtasks /create` or a Windows Service wrapper (e.g. `nssm`)

All hooks are Bun/TypeScript scripts for cross-platform compatibility, installed to a platform-specific location:
- **Linux:** `~/.local/share/unguibus/hooks/`
- **macOS:** `~/Library/Application Support/unguibus/hooks/`
- **Windows:** `%LOCALAPPDATA%\unguibus\hooks\`

On install, `unguibus install` performs four actions: (1) reads `~/.claude/settings.json`, adds its hooks alongside any existing hooks (no duplicates — matched by command path), and writes back; (2) registers the MCP server via `claude mcp add unguibus -- <binary> mcp` (idempotent — `claude mcp add` is re-runnable); (3) generates the service unit from a template bundled with the binary, writes it to the user-service location, and enables/starts it (`systemctl --user enable --now unguibus` on Linux, `launchctl bootstrap gui/$UID ~/Library/LaunchAgents/unguibus.plist` on macOS); (4) writes `~/.claude/UNGUIBUS.md` (bundled with the binary, overwritten on every install so content tracks the installed version) and wires it into `~/.claude/CLAUDE.md` — if the file does not exist, it is created containing only `@./UNGUIBUS.md`; if it does exist, the `@./UNGUIBUS.md` line is prepended (idempotent — re-running install does not duplicate the line if already present). On uninstall, the service is stopped and disabled, the unit file is removed, the MCP server registration is removed (`claude mcp remove unguibus`), `~/.claude/UNGUIBUS.md` is deleted and the `@./UNGUIBUS.md` import is removed from `~/.claude/CLAUDE.md` (the rest of the file is left intact; an empty CLAUDE.md is deleted rather than left as a ghost), and only hooks whose command path points to unguibus scripts are removed from `settings.json` — all other hooks are left intact.

**Phase 1 requirement: service-unit generation and agent-context install are part of install, not a follow-up.** `unguibus install` that only writes hooks is not a shipping install flow — it leaves the server needing to be launched by hand on every boot. The service-unit step (systemd unit on Linux, launchd plist on macOS) is what makes unguibus a background service the user does not have to think about. The `UNGUIBUS.md` + `CLAUDE.md` step (action 4) is what makes unguibus *discoverable* to the agents on this machine — without it, every fresh Claude Code session in an unrelated cwd is blind to the service and will invent parallel mechanisms (cron, remote triggers, polling scripts) rather than use the event-driven primitives already running. The content is bundled with the `unguibus` binary and reinstalled on every `unguibus install`, so it tracks the server version and never drifts. All four install actions (hooks + MCP + service unit + agent context) ship together in Phase 1; shipping a subset is a dev-mode install, not a product install.

**Binary conventions.** `unguibus --version` prints the semver string; `unguibus --help` prints usage. Both are standard on the CLI binary.

**Hooks are required, not optional.** unguibus relies on them for lifecycle events, `lastUpdated` watermark advancement, `lastHookTime` (watchdog input), and `additionalContext` delivery. On startup, the server verifies that all 7 hook entries (`SessionStart`, `SessionEnd`, `Stop`, `PreToolUse`, `PostToolUse`, `Notification`, `UserPromptSubmit`) are registered in `~/.claude/settings.json` with command paths that resolve to the server's own hooks directory (`$UNGUIBUS_HOME/hooks` if set, else the platform default). If any are missing, it exits with **code 2** (configuration error, distinguishable from a crash) and a message pointing the user to `unguibus install`. Running without hooks would leave the system half-broken (duplicate deliveries, watchdog blind) — better to fail loudly.

**Phase 1 requirement: `unguibus install` and the startup verification check.** The install flow and the startup check are **required, not deferred**. Together they form the only supported onboarding path:

- `unguibus install` MUST be implemented in Phase 1. It is the single command a new user runs to wire up hooks, register the MCP server, install the service unit, and publish the `UNGUIBUS.md` agent-context file into `~/.claude/` (with a `CLAUDE.md` reference). Without it, every new install is a bespoke manual operation (hand-edit `settings.json`, hand-run `claude mcp add`, hand-write the systemd unit, hand-copy `UNGUIBUS.md`) — that is not a product, it is a development environment.
- The startup hook-registration check (exit code 2 on missing hooks) MUST be implemented in Phase 1. Without it, a user whose `settings.json` drifts (reinstalled Claude, synced settings from another machine, edited by hand) gets a silently broken server — running, listening, never receiving hook events. The `exit 2` behavior is the signal that turns a silent failure into a diagnosable one.
- A server running with hand-registered hooks pointing at a developer's bun+source checkout is **not** a shipping state. It proves the components work; it does not prove they ship. `unguibus install` + the startup check are what convert "works on my machine" into "works on any machine" and are part of the Phase 1 cut, not a polish pass afterwards.

### Dev / test sandbox via `UNGUIBUS_HOME`

Setting `UNGUIBUS_HOME=<dir>` relocates config, DB, and hook scripts under a single directory: `$UNGUIBUS_HOME/config.toml`, `$UNGUIBUS_HOME/unguibus.db`, `$UNGUIBUS_HOME/hooks/`. `unguibus install` respects the override — it installs hooks into `$UNGUIBUS_HOME/hooks/` and registers those absolute paths in `~/.claude/settings.json`. Each sandbox uses its own `port` from its own `config.toml`, so two sandboxes on the same machine don't conflict.

**Service unit naming.** Sandbox installs use a derived service name — `unguibus-<basename-of-UNGUIBUS_HOME>.service` — so `systemctl --user enable unguibus` on the primary install doesn't collide with sandboxes. If you'd rather run a sandbox manually (no service unit), skip `unguibus install --service` and launch the server directly with `UNGUIBUS_HOME=/path bun /path/to/server.ts`.

**Sandbox overhead caveat.** `~/.claude/settings.json` is shared across all Claude invocations. Every registered unguibus hook (primary + every sandbox) fires on every Claude session — each hook targets its own server's port via the `config.toml` at its hook directory, so they don't collide, but the HTTP overhead compounds. For full isolation from a primary install, point Claude at a separate settings file (e.g. via `CLAUDE_HOME` or whatever Claude provides), so the sandbox's hooks aren't registered globally. The installed hooks for each sandbox only run *the sandbox's own server* because the absolute path in `settings.json` points at that sandbox's hooks directory (which in turn reads that sandbox's config to find its port).
