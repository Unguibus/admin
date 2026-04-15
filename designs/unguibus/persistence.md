# Persistence

## SQLite

Events and server state live in SQLite via Bun's built-in SQLite bindings. SQLite is the right choice for a single-user local service: it's embedded (no separate process), durable across restarts, and queryable. The database file location follows platform conventions (see [config.md](config.md) for paths).

## What's stored

Four logical categories:

- **Events** — the append-only event log. The hot-path queries are "events matching a type pattern since a watermark" (delivery) and "events older than TTL" (retention sweep). The schema and indexes follow from those two shapes.
- **Directory tasks** — point-to-point inbox per cwd per queue. Undelivered tasks feed the agent loop's delivery merge; delivered tasks are kept for audit until the retention sweep.
- **Directory state** — per-cwd watermarks (`lastUpdated`, `pendingLastUpdated`), active pid, watchdog fields (`lastHookTime`, `pendingWarning`), spawn failure tracking. Rows are created on first reference (config subscription, task enqueue, or hook arrival) and survive indefinitely unless the orphan sweep clears them.
- **Connector state** — previous output hash and `lastRunTime` per connector. Keyed by `name` so rename = delete + add.

## No dynamic subscriptions table

Subscriptions are config-only. There is no runtime subscribe/unsubscribe API and no DB subscriptions table. The reason (R7 #5): cwd-keyed routing means every routing target is knowable at authoring time — a developer writing `designs/unguibus/DESIGN.md` knows which directory should react to `service.github.pr-updated.unguibus.designs.*`. Dynamic subscriptions were a workaround for session-id ephemerality (you couldn't know the session id ahead of time, so you subscribed at runtime). Once the routing key switched to cwd, the workaround became unnecessary and the API surface shrank.

## Directory normalization

Paths are normalized before storage: absolute, symlinks resolved, trailing slash stripped. Two config entries that point at the same underlying directory via different spellings collapse to one row. Worktrees are distinct directories on disk and therefore distinct routing targets — this is the correct behavior; a worktree is a separate project context.

## Retention

Events expire after `defaultTTL` (default 48h). The sweep runs on startup and every `pruneInterval` thereafter, pruning expired events, delivered tasks older than `defaultTTL`, and orphaned state rows (connector state for removed connectors; directory rows with no config subscription, no undelivered tasks, null pid, and no hook activity for `directoryTTL`).

Directory rows referenced by a config subscription or holding undelivered tasks are never swept — they carry the durable watermark and inbox for that cwd across quiet periods.

## Watermark semantics

`lastUpdated` is a per-directory watermark across all events, not per-subscription. A directory that adds a new subscription mid-turn does not retroactively receive events that predate the watermark — even if those events would now match. Retroactive delivery would be surprising and hard to reason about; if history is needed, `query_events` is the explicit path.

`pendingLastUpdated` is a staging watermark: the loop sets it before spawning (so the spawned session's `SessionStart` hook doesn't double-deliver events already in the prompt), and `Stop` commits it to `lastUpdated` after a successful turn.
