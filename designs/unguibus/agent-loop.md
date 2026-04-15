# Agent Loop

## Role

The agent loop is the core of unguibus. It is load-bearing, required, and non-deferrable. Every other component — connectors, subscriptions, hooks, the REST API, the console — exists to feed or observe this loop. Without it, events pile up in queues, terminated sessions are never respawned, and the event-driven chain is broken end-to-end.

An unguibus server that serves HTTP, accepts events, and runs connectors but does not run the agent loop is not a functional server — it will appear healthy on every introspection endpoint while silently failing its primary responsibility.

## Dirty flag and adaptive backoff

The loop uses a `dirty` flag rather than a fixed polling interval. Any mutation (`publish_event`, `enqueue_task`, config hot-reload) sets `dirty = true`, causing the loop to skip its idle interval on the next spin and fire immediately. This makes delivery latency proportional to event arrival rate rather than the polling interval — common events arrive fast; quiet periods cost nothing.

Adaptive backoff adjusts the interval based on how much work the loop did in the previous pass. The more directories it spawned, the longer it backs off before checking again — giving spawned sessions time to run and commit their watermarks before the loop would re-select them.

## Spawn command selection

The loop checks for prior transcripts in the target cwd's Claude projects directory. If at least one `.jsonl` exists, it uses `claude --continue` (resume the most recent session); otherwise it uses plain `claude -p` (fresh session). This preserves conversation context across spawns for directories that have prior history.

`--dangerously-skip-permissions` is required, not optional. Loop-spawned sessions run in non-interactive `-p` mode and cannot answer permission prompts. Without the flag, any tool that asks for approval silently fails — the agent stalls with no signal. Loop-spawned sessions run trusted local automation against the user's own machine, inside the same trust boundary as the rest of unguibus.

## Spawn storm containment

The loop's contract — "for each directory with pending events, spawn `claude`" — is correct in the steady state but pathological under failure. A concrete incident during Phase 1 iteration demonstrated this: rate-limited sessions exited in milliseconds with events unconsumed, the loop immediately re-selected them (fast exit != failure from the OS's point of view), and within minutes the machine had hundreds of `claude` processes. The loop was doing exactly what the design said. The design was wrong.

Four containment mechanisms close this:

1. **Fast-exit counts as failure.** A spawn that exits in under `fastExitThreshold` (default 5s) is classified as a spawn failure regardless of exit code — no useful work happened and no hook had time to fire. This engages the exponential backoff.

2. **Global concurrency cap.** At most `maxConcurrentSpawns` (default 4) loop-spawned processes may be in-flight simultaneously. A small default protects a developer laptop's rate-limit budget; it's configurable for operators who know their capacity.

3. **Per-directory in-memory spawn lock.** A directory cannot be selected for spawn while another spawn for that cwd is already in flight — even if the DB `pid` is momentarily null between "loop decided to spawn" and "spawn succeeded." The DB `pid` column is the durable record; the in-memory lock closes the tight-window race.

4. **Third-party hook amplification is called out, not contained.** Hooks registered in `~/.claude/settings.json` that themselves invoke `claude` multiply every unguibus spawn by some unknown factor. unguibus governs only spawns it initiates; the install flow warns if it detects hook entries it did not register.

Together these give the invariant: under any load and failure mode, loop-spawned `claude` processes are bounded above by `maxConcurrentSpawns`, and a directory that cannot make progress engages exponential backoff within one loop pass.

## Watchdog

Spawned `claude` processes can hang indefinitely — network wedge, stuck tool, infinite loop. Without intervention, `pid` stays live in DB, the loop skips the directory, and events pile up forever.

Two thresholds on `lastHookTime` (updated by any lifecycle hook from the cwd):
- `warnAfter`: inject a warning into the session's next `additionalContext` delivery.
- `killAfter`: kill the pid, clear DB state, let the loop respawn.

The watchdog is **required** and ships alongside the loop — it cannot be added later because it runs as a loop step.

## Startup pid reconciliation

On server start, unguibus scans all directory rows with a non-null `pid` and verifies each is still alive and matches a `claude` process. Stale pids (dead or recycled to an unrelated process) are cleared; matching live pids are left in place. This guards against the pid recycling window that opens across server restarts.

## Directory takeover

When `SessionStart` fires from a cwd that already has a live `pid` registered (a different process), the old process is killed and the new one takes over. This is load-bearing: if the code merely compares pids idempotently without killing, two `claude` processes can advance the same directory's watermark simultaneously, corrupting `lastUpdated` bookkeeping and duplicating event delivery. Single-writer semantics per directory require the explicit kill-then-take-over sequence.

Forked sessions (`claude --fork-session`) get a new `session_id` but stay in the same cwd — they hit the same takeover branch as any other `SessionStart`, no special handling needed.

## Watermark and delivery semantics

`lastUpdated` is a directory-level watermark across all subscriptions for that cwd. Events are delivered in ingestion order (ascending `publishedAt`), capped at `maxEventsPerDelivery`. If more events are pending, `pendingLastUpdated` is set just before the (N+1)th event so the remainder is picked up on the next cycle.

The prompt-argument delivery (loop spawn) and the hook-delivery (SessionStart claim) are non-overlapping by design: the loop sets `pendingLastUpdated = now` before spawning, so the spawned session's `SessionStart` claim sees the advanced watermark and finds no new events — the prompt argument is the only delivery path for the events the loop had in hand.
