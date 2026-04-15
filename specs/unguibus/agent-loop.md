# Agent Loop

**Status:** Draft  
**Applies to:** unguibus v0.1+  
**Supersedes:** —

---

The key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY in this document are to be interpreted as described in RFC 2119 and RFC 8174.

---

## Overview

The agent loop MUST run continuously from server start. The server MUST NOT serve HTTP without the loop running.

## State

The loop maintains:
- `dirty` (boolean) — set `true` by any mutation; cleared at the start of each pass.
- `lastLoopTime` — timestamp of the last loop execution.
- In-memory cache of subscription patterns and directory state — refreshed only when `dirty` is observed.
- In-memory spawn lock set — directories currently being spawned.
- In-memory in-flight count — current number of live spawned processes.

## Loop algorithm

Each loop pass MUST execute steps 1–8 in order:

1. **Compute threshold.**
   - If `dirty`: threshold = `lastLoopTime + backoff`
   - If not dirty: threshold = `lastLoopTime + loopInterval + backoff`
   - If `now < threshold` → yield to Bun's event loop and repeat from step 1.

2. **Observe and clear.** Read-then-clear atomically on Bun's single-threaded event loop:
   - `wasDirty = dirty`, then `dirty = false`
   - `lastLoopTime = now`
   - `startTime = now`

3. **Refresh cache.** If `wasDirty`: reload subscription patterns and directory state from DB.

4. **Build pending set.** Collect directories with pending work (sets deduplicate):
   - For each `[[subscriptions]]` entry: if the directory has events matching its pattern since `lastUpdated` → add to set.
   - For each directory with undelivered tasks (`deliveredAt IS NULL`) → add to set.

5. **Spawn.** For each directory in the set:
   - If directory `pid` is alive → **skip** (active session running; hooks handle delivery).
   - If `spawnBackoffUntil > now` → **skip**.
   - If in-flight count ≥ `maxConcurrentSpawns` → **defer** (leave pending, pick up next pass).
   - If directory is in the in-memory spawn lock set → **skip**.
   - Add directory to in-memory spawn lock set.
   - Set `pendingLastUpdated = now` in DB.
   - Determine spawn command:
     - If `~/.claude/projects/<cwd-encoded>/` contains at least one `*.jsonl`: use `claude --dangerously-skip-permissions --continue -p "<events>"`.
     - Otherwise: use `claude --dangerously-skip-permissions -p "<events>"`.
   - Spawn with `cwd = <directory>`.
   - **On success:** store `pid` in DB; reset `spawnFailures = 0`; clear `spawnBackoffUntil`; increment in-flight count.
   - **On failure or fast-exit:** clear `pendingLastUpdated`; increment `spawnFailures`; set `spawnBackoffUntil = now + min(2^spawnFailures seconds, 1h)`; if `spawnFailures` crosses `spawnFailureThreshold`, publish `service.unguibus.spawn-failed.<cwd-encoded>`.
   - Remove directory from spawn lock set on both success and failure paths.

6. **Watchdog.** See §Watchdog.

7. **Compute backoff.** `backoff = (now - startTime) * len(set) * backoffFactor`.

8. **Go to 1.**

## Fast-exit detection

A spawned `claude` process that exits in under `fastExitThreshold` (default `5s`) MUST be classified as a spawn failure regardless of its exit code.

## Spawn storm containment

**Global concurrency cap.** The server MUST maintain an in-memory count of currently in-flight loop-spawned processes. When this count reaches `maxConcurrentSpawns`, the loop MUST defer additional directories rather than spawn them. The count MUST be maintained in memory (not by querying the OS process table).

**Per-directory spawn lock.** A directory MUST be added to the in-memory spawn lock set at the instant the loop commits to spawning it, and MUST be removed on both success and failure paths. A directory in the lock set MUST NOT be spawned again, even if its DB `pid` is null.

## Watermark and delivery

Events MUST be delivered in ascending `publishedAt` order. The result set MUST be capped at `maxEventsPerDelivery`. If more events are pending, `pendingLastUpdated` MUST be set to the `publishedAt` of the last delivered event (the loop picks up the remainder on the next pass).

The self-event filter MUST apply: events with `source = "urn:unguibus:hook:<cwd-encoded>"` for the same directory MUST NOT be delivered to that directory.

Events formatted for delivery MUST use the format specified in `specs/unguibus/events.md §Event formatting`.

## Watchdog

Each loop pass (step 6) MUST check every directory with a non-null `pid`:

- If `now - lastHookTime > warnAfter` AND `pendingWarning` is false: set `pendingWarning = true` in DB.
- If `now - lastHookTime > killAfter`: send SIGTERM to `pid`; wait up to 2s; send SIGKILL if still alive; clear `pid`, `pendingLastUpdated`, `pendingWarning` in DB.

The `pendingWarning` flag is read and cleared atomically by `claim_pending_events` (inside the delivery hook). When `pendingWarning` is true, the next delivery hook MUST prepend the warning text to `additionalContext`:

> ⚠️ This session has been idle for `<warnAfter>` and will be terminated in `<killAfter - warnAfter>` unless activity resumes.

A hook firing that clears `pendingWarning` also updates `lastHookTime`, resetting the kill timer.

## Startup pid reconciliation

On server start, the server MUST scan all directory rows with a non-null `pid` and:

1. Check if the pid is alive.
2. Check if the process name (basename) matches `claude`.

If either check fails: MUST clear `pid`, `pendingLastUpdated`, and `pendingWarning` for that directory.
If both hold: MUST leave `pid` in place.

Note: if `claude` runs as a `node` or `bun` script, the process name may be `node`/`bun` — in that environment the name check is weakened to "alive pid is trusted."

## Directory takeover

When `SessionStart` fires from a cwd that already has a live `pid` registered (and the incoming pid differs):

1. MUST send SIGTERM to the existing `pid`; wait up to 2s; send SIGKILL if still alive (Windows: `TerminateProcess` unconditionally).
2. MUST store the new `pid` and update `lastKnownSessionId`.
3. MUST clear `pendingLastUpdated`, `pendingWarning`, `spawnFailures`, and `spawnBackoffUntil`.

This sequence MUST be explicit — an idempotent compare-and-skip is NOT acceptable. See design rationale in `designs/unguibus/agent-loop.md`.

## Pause state

The agent loop MUST support a `paused` boolean flag. When `paused` is `true`:
- The loop MUST skip step 5 (spawn) entirely — no new sessions are spawned.
- The loop continues running (steps 1–4, 6–8 execute normally) so it remains responsive to unpausing.
- Watchdog checks (step 6) MUST still execute — pausing does not protect hung sessions from the kill threshold.

`paused` MUST be persisted to `server_settings` (key `"paused"`) whenever it changes, so the state survives server restarts.

On startup, the server MUST read `paused` from `server_settings`; if the key is absent, `paused` defaults to `false`.

`paused` is toggled via `POST /agent-loop/paused` (see `specs/unguibus/rest-api.md`).

## Mutations set dirty

Any of the following MUST set `dirty = true` immediately:
- `publish_event`
- `enqueue_task`
- Config hot-reload (valid new config accepted)
