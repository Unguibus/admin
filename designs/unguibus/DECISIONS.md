# unguibus design decisions

Running log of DACI-style design decisions made while iterating on `README.md`. Each entry: problem, options considered, chosen option + rationale. Organized by round.

---

## Round 1–3 (pre-summary, reconstructed from conversation)

### R1 — Event schema
Adopted CloudEvents 1.0 envelope. Added `type` convention `<category>.<origin>.<action>.<resource...>`. Wildcard `*` matches exactly one segment, pattern must match full type.

### R1 — Storage
SQLite via Bun's built-in bindings. Platform-specific DB path. Events, subscriptions, tags, session state, connector state all in one DB.

### R1 — Config location
Platform-specific TOML at `~/.config/unguibus/config.toml` (Linux) and equivalents.

### R2 — Adaptive loop pacing
Kept a single main loop with a `dirty` flag. `publish_event` sets `dirty`; loop skips idle interval on next spin. Backoff = `(now - startTime) * len(sessionSet) * backoffFactor`, self-regulating under load.

### R2 — Merging clawctopus into unguibus
Connectors became a core component of unguibus. clawctopus folded to a redirect.

### R2 — Dropping clawbby coupling
Removed clawbby references from unguibus docs; clawbby is a downstream consumer, not a component.

### R3 — Events vs. subscriptions as separate concerns
Kept them separate. Events are immutable records; subscriptions are routing rules.

### R3 — Session dedup via set
Loop builds a set of sessions-to-trigger. A session matched by multiple subscriptions still fires exactly once per cycle. Duplicates collapse naturally.

### R3 — `maxEventsPerDelivery` cap
Added config cap (default 50). If exceeded, `pendingLastUpdated` set to 1ms before the N+1th event's timestamp so the remainder is picked up next cycle.

### R3 — Lifecycle events for all hooks
Every hook publishes a corresponding event (`agent.claude.<hook>.<sessionId>`). CloudEvents `source` = `"unguibus/hook/<sessionId>"`. Enables audit/reporting.

### R3 — Four delivery hooks (not all)
`SessionStart`, `UserPromptSubmit`, `PreToolUse`, `Notification` deliver events via `additionalContext`. `PostToolUse` would but isn't implemented upstream. `Stop` and `SessionEnd` don't support `additionalContext`.

### R3 — Silent hook failures
All hooks fail silently if server unreachable. System self-heals via at-least-once delivery, session takeover, dead-pid detection.

### R3 — Watermark semantics
`lastUpdated` + `pendingLastUpdated` watermark pattern. Set `pendingLastUpdated` BEFORE query to avoid drops. `Stop` promotes pending → committed.

### R3 — Pretty event format
Horizontal bars, human-friendly, not "unguibus-branded." Same text for `-p` prompt and `additionalContext`.

### R3 — `source` not overloaded
CloudEvents `source` kept as publisher identity. Event type's `origin` segment = subject (what the data is about). Distinct concepts.

### R3 — Connectors renamed from "watchers"
Terminology: connector after agent loop, then connector loops.

### R3 — Event TTL (default 48h)
Expired events pruned automatically. Configurable.

### R3 — Sub/tag mutations are idempotent from caller's view
Smart add/remove semantics. (Formalized in R4.)

### R3 — Layered CLI/MCP/REST architecture
Layered: internal services with REST + MCP as parallel wrappers, CLI wraps REST. (Refined in R5 #29.)

---

## Round 4

### R4 #1 — Watchdog for hung claude processes
**Chosen: F (graceful warning + scheduled kill).**
`warnAfter` (default 20m): publish warning mechanism. `killAfter` (default 30m): kill pid, clear `pendingLastUpdated`, loop respawns. Delivery mechanism later revised in R5 #1.

### R4 #2 — Connector ordering in the loop
**Chosen: D (decouple entirely).**
Connectors run on their own timers, not part of agent loop. `publish_event` sets `dirty` which wakes agent loop.

### R4 #3 — REST `get_pending_events` `since` param
**Chosen: A (add `?since=<iso8601>` query param).**
Matches `query_events` pattern.

### R4 #4 — Pretty-format timezone ambiguity
**Chosen: D (relative + absolute).**
`5 min ago (Apr 11, 2:30 PM PDT)`.

### R4 #5 — Caller-provided timestamps and ordering
**Chosen: B (separate `publishedAt`).**
`time` = occurrence time (caller-controllable, per CloudEvents). `publishedAt` = server-assigned ingestion time, drives ordering and watermarks. Prevents backfilled/past-dated events from being silently skipped.

### R4 #6 — DB uniqueness for subscriptions and tags
**Chosen: C (`UNIQUE` + `INSERT OR IGNORE`).**
Idempotent `subscribe` / `tag`. Dedup is a correctness no-op (loop set handles it); uniqueness is for clean listing and unambiguous `unsubscribe`.

---

## Round 5

### R5 #1 — Watchdog warning delivery path
**Chosen: hook-based `additionalContext` via a `pendingWarning` bit.**
Explored channels (MCP research-preview feature); rejected because there's no way to tie MCP session ID to Claude session ID, so server can't route. Warning rides the same `additionalContext` channel as events, but via a per-session flag rather than a queued event.

### R5 #2 — Dirty-loop busy-spin
**Chosen: C (accept it).**
No minimum backoff. Self-regulating via step 7's backoff calc. Synchronous `continue` yields to Bun's event loop; not a true spin.

### R5 #3 — Session row cleanup
**Chosen: A+D (TTL + manual purge) refined per user rule.**
Session rows with ≥1 tag persist indefinitely. Untagged sessions expire after `sessionTTL` (default 30d) from `lastHookTime`. Row creation is explicit (subscribe/tag), not implicit on any reference.

### R5 #4 — `POST /events` response shape
**Chosen: A (return full event on POST /events; 204 on mutations).**

### R5 #5 — Install/uninstall CLI
**Chosen: A (add `install`, `uninstall` to flat CLI).**
`reset` was also added here then removed in R5 #20.

### R5 #6 — Cache invalidation
**Chosen: D (extend `dirty` to cover cache).**
All mutations (publish/subscribe/tag) set `dirty`. Cache refresh is dirty-triggered, not TTL-based. TTL dropped entirely.

### R5 #7 — `publish_event` `id` idempotency
**Chosen: C (idempotent on caller-supplied `id`).**
201 on first publish, 200 on repeat with same `id`. Enables retryable publishers.

### R5 #8 — Config duration format
**Chosen: A (ms-style).**
Units: `ns`, `us`/`µs`, `ms`, `s`, `m`, `h`, `d` (=24h), `w` (=7d). Compound allowed (`1h30m`). No `y`.

### R5 #9 — Event pretty-format shows `from:`
**Chosen: A reversed.**
Labeled headers: `from:` (source), `type:` (CloudEvents type), `when:` (time). Rejected `subject:` as label because it collides with actual CloudEvents `subject` field.

### R5 #10 — `Stop` hook watermark semantics for new mid-turn subs
**Chosen: A (accept; documented).**
`lastUpdated` is session-level, not per-subscription. New mid-turn subs don't retroactively receive older events. Use `query_events` for history.

### R5 #11 — Self-feedback loop on lifecycle events
**Chosen: A (filter self-events at delivery).**
`get_pending_events` excludes events with `source = "unguibus/hook/<sessionId>"` for that session.

### R5 #12 — Connector scheduler
**Chosen: B (shared scheduler loop with `lastRunTime` checks).**
Same timestamp-driven pattern as agent loop. Avoids `setInterval` fragility around config reload and graceful restart.

### R5 #13 — `query_events` ordering and pagination
**Chosen: C+D.**
Order by `publishedAt`, default `desc` (newest first). Explicit `order` param. `offset` kept for small browsing; large pagination uses `since`/`until` cursors.

### R5 #14 — `untag` removing last tag
**Chosen: A (TTL clock starts; no immediate delete).**
Non-destructive. Row and direct subs persist through `sessionTTL` of inactivity.

### R5 #15 — Event count pluralization
**Chosen: A (`"1 new event"` / `"N new events"`).**

### R5 #16 — Spawn failure handling
**Chosen: D (check + retry backoff + telemetry event).**
On spawn failure: clear `pendingLastUpdated`, increment `spawnFailures`, exponential backoff `spawnBackoffUntil` (capped at 1h). After N failures (default 3), publish `agent.claude.spawn-failed.<sessionId>`.

### R5 #17 — Config reload
**Chosen: TTL-based periodic poll.**
`configReloadInterval` (default 30s) polls mtime. On change: parse, diff, apply. Subs/connectors/durations hot-reload; `port` requires restart. Invalid config → log error, retain previous.

### R5 #18 — REST body shapes
**Chosen: A (CloudEvents structured JSON for events, simple JSON for subs/tags).**

### R5 #19 — Nested `data` rendering
**Chosen: A (YAML-style indent).**
Two-space indent per nesting level. Arrays as `- item`.

### R5 #20 — `unguibus reset <sessionId>` removed
**Dropped.**
Use case (unsticking a pid-recycled session) too narrow. Watchdog + session takeover cover the common cases. Removed from CLI and watchdog docs.

### R5 #21 — Subscription/type validation
**Chosen: C (grammar + validate at both subscribe and publish).**
Regex: `^[a-zA-Z0-9-]+(\.([a-zA-Z0-9-]+|\*))*$`. Enforced at API boundary; malformed values never enter DB.

### R5 #22 — Hooks are required, not optional
**Chosen: A (fail startup if hooks missing).**
Server verifies hooks in `~/.claude/settings.json` on startup. Exits with error pointing to `unguibus install` if absent.

### R5 #23 — `specversion` / `datacontenttype` storage
**Chosen: B (don't store; reconstitute at API boundary).**
They're protocol constants. No storage waste.

### R5 #24 — `list_sessions` action
**Chosen: D (skip; out of scope).**
unguibus is event-driven execution, not a session registry. Saved as project memory.

### R5 #25 — `dirty` flag read/write race
**Non-issue, documented.**
Bun single-threaded event loop; synchronous statements between `await` points run atomically.

### R5 #26 — Pid reconciliation on startup
**Chosen: D (liveness + comm check).**
On startup, for each session with `pid`: check liveness AND that the process is `claude` (`/proc/<pid>/comm`, `ps`, Win32 API). Clear if either fails. Guards against pid recycling across restarts.

### R5 #27 — `origin` = subject convention
**Chosen: A.**
`origin` in event type = what the data is about. Spawn-failed becomes `agent.claude.spawn-failed.<sessionId>` (it's about a Claude session). Publisher identity lives in CloudEvents `source`.

### R5 #28 — `claim_pending_events` added
**Chosen: C (split).**
`get_pending_events` stays as pure-read introspection. New `claim_pending_events` atomically resolves + formats + advances `pendingLastUpdated` for hook delivery. No race.

### R5 #29 — CLI output format
**Chosen: A (human default, `--json` flag).**
Also corrected architecture: REST API and MCP are parallel thin wrappers over internal services; CLI hits REST. No MCP→REST chain.

### R5 #30 — Health check response
**Chosen: B.**
`{"status": "ok", "version": "<semver>", "uptimeSeconds": <n>}`.

### R5 #31 — Project-level hook install
**Chosen: A (user-global only).**
One server per user, shared across projects. Project-level install adds complexity with no gain.

### R5 #32 — Connector command failure
**Chosen: C.**
Non-zero exit → skip hash, no event, `lastRunTime` still advances. After N consecutive failures (default 3), publish `service.unguibus.connector-failed.<connectorName>` with exit code and stderr.

### R5 #33 — Dev mode path override
**Chosen: B (`UNGUIBUS_HOME` env var).**
One env var relocates config, DB, and hooks to a single dir for sandboxed dev/test.

---

## Round 6 — Monorepo promotion + read-only console package

### R6 #34 — Repo placement for the Electron console
**Chosen: monorepo in the existing unguibus repo.**
The console is an introspection surface on the server's own state, not an independent app. Schema / contract drift between server and console would silently break observability, and splitting them doubles release coordination for no gain. The unguibus repo is promoted to a monorepo with `packages/server/` (existing code) and `packages/console/` (new). Rejected: separate project repo (clawbby and clawnchpad are separate because they have independent existence; console does not). Rejected: single-package with UI folder (Electron's build + dependency footprint shouldn't pollute server installs).

### R6 #35 — Console package name
**Chosen: `console` (`@unguibus/console`, binary `unguibus-console`).**
Shortest accurate name; matches first-party admin-UI conventions (GCP Console, AWS Console). Rejected: `inspector` (overpromises single-object drill-down), `dashboard` (generic), `ops` (implies control, which the package explicitly does not do), `ui` (collides on future UIs), `observer` (reads as a technical pattern name).

### R6 #36 — Console-to-server communication channel
**Chosen: HTTP-only against the existing REST API, extended with four read-only introspection endpoints (`GET /queues`, `GET /connectors`, `GET /subscriptions`, `GET /agent-status`).**
Keeps the console honest to the same API contract external tools see; prevents DB-schema coupling; supports remote-server inspection later without refactor. Rejected: direct SQLite read (bypasses API contract, couples console to schema). Rejected: hybrid SQLite + HTTP (two coupling surfaces for no performance benefit at this scale). SSE / WebSocket live-streaming is deferred — 1–2s HTTP polling is sufficient for Phase 1; SSE endpoint (`GET /events/stream`) may be added later as an additive, non-breaking change.

### R6 #37 — Server + console release coupling
**Chosen: single version, single tag, single CHANGELOG.**
Root `package.json` version is authoritative per `processes/source-control.md` "Monorepo" clause; per-package `package.json` files mirror it on release. One GitHub Release ships both artifacts. CHANGELOG entries use `[server]` / `[console]` prefixes where scope isn't obvious. Rejected: independent SemVer per package (would require a compatibility matrix the coupling doesn't warrant). Rejected: lockstep versions but separate CHANGELOGs (two docs invite divergent narratives). Rejected: console as a pre-release track under the server's version (SemVer complexity without user benefit; Initial Version policy already handles pre-stable phases via `0.y.z`).

---

## Round 7

### R7 #1 — Routing key: directory, not session id
**Chosen: subscriptions and delivery are keyed by working directory (cwd); tags are removed entirely; spawning uses `claude --continue` in the cwd (falling back to plain `claude -p` if no prior session exists in that cwd).**

The session-id model had three structural problems that compounded as Phase 1 progressed:

1. **Session ids are ephemeral, cwds are durable.** A user runs `claude`, works for a day, closes the terminal, opens a new one tomorrow in the same directory — that's a new `session_id`, but from the user's perspective it's "the same project." Subscriptions tied to `session_id` silently go stale across any session boundary, requiring the user (or an orchestrator) to re-subscribe. Forked sessions compound the problem (R3 forked-sessions carve-out was a symptom). A directory is the identity a user already thinks in: "I want unguibus watching *this project*."

2. **Tag-based subscriptions duplicated the directory concept badly.** In practice every tag in Phase 1 iteration was "the tag for this cwd" — `designs-watcher`, `unguibus-dev`, etc. The tag table, `list_tags` / `tag` / `untag` actions, and the `sessionTTL` cleanup rules (R4 #6, R5 #14) existed to emulate directory-scoped subscription that the design could have offered directly. Removing tags deletes ~10% of the action surface (`tag`, `untag`, `list_tags`), an entire DB table with its TTL/uniqueness rules, and the entire "is this session untagged long enough to prune?" sweep branch.

3. **`claude --resume <id>` fails when the session id is no longer valid.** `--resume` requires the exact session id to still exist in Claude's on-disk session store. If the user or Claude ever rotates session state (updates Claude, syncs settings, prunes old sessions), unguibus's stored `sessionId` becomes a dead pointer and every spawn fast-exits. `claude --continue` instead resumes the most recent session in the current cwd, which is the behavior the design actually wanted all along.

**Spawn rule.** The loop iterates cwds (not session ids) with pending events. For each cwd:
- If `~/.claude/projects/<encoded-cwd>/*.jsonl` contains at least one transcript, spawn `cd <cwd> && claude --continue -p "<events>"`.
- Otherwise spawn `cd <cwd> && claude -p "<events>"` (creates a new session in that cwd).

The presence check is a single directory-read against a well-known path; no registry lookup against Claude itself. The fallback matters because `--continue` with no prior session errors out, and the event delivery shouldn't drop just because the cwd happens to be fresh.

**Self-event filter.** Lifecycle-event source URN becomes `urn:unguibus:hook:<cwd-encoded>` so the filter "a cwd doesn't receive events it emitted" matches cwd-to-cwd. Session id is preserved in event `data` for display and cross-reference but is no longer the routing key.

**Storage.** `sessions` table → `directories` table, keyed by absolute, normalized cwd path. Columns: `directory`, `lastUpdated`, `pendingLastUpdated`, `pid`, `lastHookTime`, `pendingWarning`, `spawnFailures`, `spawnBackoffUntil`, and an informational `lastKnownSessionId` (most recent `session_id` reported by a hook from this cwd; used for diagnostics, not routing). Direct subscriptions table becomes `(directory, pattern)` with `UNIQUE(directory, pattern)`.

**REST API.** `/sessions/:sessionId/*` → `/directories/:encodedPath/*`. The path segment is the absolute cwd URL-encoded (so `/home/alice/proj` becomes `%2Fhome%2Falice%2Fproj`). `/sessions/:sessionId/tags` endpoints are deleted outright. Hooks POST to `/hooks/:hookName` with both `session_id` and `cwd` in the body (Claude Code hooks already provide `cwd` — per [hooks doc](https://code.claude.com/docs/en/hooks.md)).

**Config.** `[[subscriptions]]` gains `directory = "<absolute path>"` in place of `tag = "<name>"`. Directories must exist at config load time (validation error if not). A single pattern may appear in multiple `[[subscriptions]]` entries with different directories; fan-out is per-directory.

**Concurrent sessions in the same cwd.** The "old-pid takeover" branch (R3 session takeover) still applies, but keyed on cwd: if a `SessionStart` fires from cwd X and the directory row already has a live pid, kill-then-take-over the same way. Because `claude --continue` always resumes the most recent session in the cwd, two concurrent `claude` invocations in the same cwd were already a data hazard at the Claude layer — unguibus inherits Claude's "most-recent wins" semantics and stays out of the way.

**Forked sessions stop being a special case.** A forked session stays in the same cwd, so cwd-keyed routing picks it up with no carve-out. R3's forked-sessions decision becomes moot.

**`--no-session-persistence` warning is dropped.** That warning existed because `--resume <sessionId>` fails on ephemeral sessions. `--continue` + new-session fallback sidesteps it — ephemeral sessions simply never reach the `--continue` branch because no transcript file exists on disk.

**Supersedes:**
- R3 session dedup via set (replaced with cwd dedup via set — same principle, new key)
- R3 forked-sessions carve-out (no longer needed)
- R4 #6 (tag UNIQUE constraints) — obsolete
- R5 #14 (untag / sessionTTL behavior) — obsolete; directory rows persist as long as the directory exists on disk, no TTL
- Entire tag-based subscription mechanism introduced in R1/R3

**Retained:** R5 #27 (origin = subject convention) stands — origin is still "the system the data is about," independent of routing key. R5 #24 (session management out of scope) stands even harder — unguibus now doesn't touch session ids for routing at all.

**Rejected alternatives.**
- *Keep both tag-based and directory-based subscriptions.* Two routing keys doubles the mental model and the test surface to cover no use case the directory model doesn't already cover.
- *Project-name / slug identifiers instead of raw paths.* Adds a name-to-path registry for no real gain; users already think in paths, and `unguibus subscribe <pattern>` in a shell defaults the directory to `$PWD` cleanly.
- *Session-id routing with a "session group" alias.* Pushes the ephemerality problem down a layer without solving it.

**Implementation impact.** PR #6 (spawn-storm containment) was written against the session-id model — its concurrency cap, in-memory spawn lock, and fast-exit detection transfer directly to cwd-keyed state but the key type changes throughout. Expect a substantial follow-up PR after this decision lands; the containment *invariants* are unchanged, only the keying.

### R7 #2 — System messages with auto-subscribe
**Chosen: add a first-class `send_system_message(directory, message, [source])` action for arbitrary out-of-band signaling to a specific working directory; auto-subscribes the target if not already subscribed.**

The normal event stream is *subscribed* traffic — the target directory has opted in to some set of patterns (connector pushes, hook events, custom publishers) and reacts accordingly. What has been missing is an **arbitrary signaling channel**: a way for an operator, another agent, or the server itself to send a one-off string to a specific cwd without having to know or modify its subscription graph. Use cases are deliberately open-ended:

- Pokes to unstick or redirect an idle agent.
- One-shot instructions ("stop what you're doing and merge the PR you just opened").
- Operator announcements ("going offline for 20 min; don't start long tasks").
- Orchestrator → worker handoffs when an agent needs to pass context that doesn't belong on the normal event stream.
- Debugging / ad-hoc introspection ("print your current state to stderr").

The channel is content-agnostic; unguibus doesn't interpret the message, it just routes it. Receivers decide what to do.

**The name.** "System message" mirrors how Claude Code agents already consume out-of-band text: a `<system-reminder>` block is injected context, not a user turn, and the model handles it differently than subscribed traffic. The name marks that framing — "system message" is *not* a normal event the receiver subscribed to, it's an external nudge — and avoids overloading the already-busy word "message" (events are messages; hook-delivered text is a message; etc.).

**Poke-like uses are one case, not the only case.** Early framing thought of this as "the safer poke," but that undersells it. The poke problem — bypassing spawn-storm containment, losing audit trail — is solved by this design because the message is a normal CloudEvent going through the loop. Every other arbitrary-signaling use case inherits the same safety for free. Framing it as a general channel first, with "poke" as an instance, matches the scope.

**The action.** `send_system_message(directory, message, [source])`:
- Validates `directory` (absolute path, exists on disk, normalized) — same rules as `subscribe`.
- Publishes a CloudEvent with `type = "system-message.<cwd-encoded>"`, `source = <caller-provided or "urn:unguibus:sender">`, `data = {"message": "<text>", "sender": "<caller identity or null>"}`.
- Idempotently creates a direct subscription `(directory, pattern="system-message.<cwd-encoded>")` so the loop picks it up even if the directory has no prior subscription — one of the things that makes this a *safer* poke than calling `claude` yourself is that the target doesn't need to have been pre-configured.

**Routing.** `system-message.<cwd-encoded>` fits the existing type grammar (alphanumeric + hyphen segments). Because the cwd is embedded in the type, a subscription to `system-message.<cwd-encoded>` is structurally unique per directory; the auto-subscribe is the pattern+directory pair, consistent with every other subscription shape.

**Why auto-subscribe.** Without auto-subscribe, the first poke to a fresh cwd would be silently dropped (no subscription, no routing). Requiring the caller to subscribe first before sending is boilerplate that an admin-flavored API should hide — the mental model the user has is "send this cwd a system message," not "create a routing entry, then publish an event that happens to match it." The subscription is durable — subsequent messages to the same cwd use the subscription created on the first call.

**Why not a generic `poke` verb.** A "poke" connotes "wake up without payload." A system message carries content. The content is what makes it useful: the sender can explain *why* they're poking (finish this task, respond to X, check Y). The action is deliberately named `send_system_message` rather than `poke` because the payload is part of the contract.

**Safety properties this gives us.**
- **Goes through the loop**, so spawn-storm containment (concurrency cap, fast-exit detection, backoff) applies automatically.
- **Observable.** System-message events show up in `query_events`, `/queues`, the console's Queues view.
- **Auditable.** The CloudEvents `source` field attributes the sender; nothing is anonymous.
- **Composable.** A sent system message is an event like any other. A subscriber elsewhere can react to `system-message.*` patterns (e.g. a logging consumer) without special-casing.
- **No orphan processes.** The agent loop owns all `claude` spawns; the sender never spawns directly.

**REST.** `POST /directories/<encoded-path>/system-messages` with body `{"message": "<text>", "source": "<optional uri>"}`. Returns `201` with the created event body.

**CLI.** `unguibus send-system-message "<message>" [--directory <path>]` where `--directory` defaults to `$PWD`. Convenience wrapper over the REST endpoint.

**MCP.** New tool `send_system_message` with the same signature as the action, for agent-to-agent messaging.

**Rejected alternatives.**
- *Call it just "send message".* Ambiguous with the event stream — "message" is overloaded in a system that routes lots of messages (events are messages; hook-delivered text is a message; etc.). "System message" disambiguates: this is the out-of-band channel.
- *Make this a special "system poke" event type outside the normal pattern system.* Would require a parallel routing path and break the "everything is a CloudEvent" invariant. A system message is just an event with a reserved type prefix; it doesn't need special-casing.
- *Require explicit pre-subscribe before sending.* Creates a trap for first-time pokes; removes the safety story ("just send, it'll work"). The subscription concept is leaky-abstraction for callers who just want to contact a project.
- *Use `urn:unguibus:sender` as source always and discard who sent it.* Loses attribution. An agent receiving a system message should be able to see who asked — that's most of the context for whether to act on it.

### R7 #3 — Per-subscription prompt for delivered events

**Chosen: `[[subscriptions]]` entries (config and direct) gain an optional `prompt` string. When a subscription fires, the spawned / resumed `claude` invocation receives the prompt wrapped around the event payload, so the agent knows what to *do* with the events rather than treating them as informational status.**

**Problem.** In the field (2026-04-13), a dev agent receiving events via `claude --continue -p "<events>"` was observed reading the events and responding "No response requested." with no tool calls — treating the injected text as status, not as a task. The root cause is that the delivered events are just a rendered list of event bodies; nothing in the prompt tells the receiving agent what role it is playing or what outcome is expected. Any recipe that happens to work today relies on the receiver inferring intent from event content, which is brittle across model versions, context-compactions, and agents that weren't specifically primed for this subscription.

The subscription is the natural place to pin that intent: whoever created the subscription knows *why* events matching this pattern should land in this cwd. That knowledge should travel with the subscription, not live in the receiver's head.

**Shape.**

- Config:
  ```toml
  [[subscriptions]]
  pattern = "service.github.pr-created.unguibus.*"
  directory = "/home/alice/code/unguibus"
  prompt = "A new PR was opened on an unguibus-org repo. Review the diff, check it against DESIGN.md, leave self-review comments."
  ```
  `prompt` is optional. Absent ⇒ events are delivered bare (current behavior).
- Direct subscriptions (`POST /directories/<encoded>/subscriptions`) accept an optional `prompt` field in the body; `GET` returns it; `DELETE` is unchanged (keyed on `(directory, pattern)`).
- `send_system_message` already carries its own text in `data.message` and does NOT use the subscription prompt — its own payload *is* the instruction. The per-subscription prompt is for *subscribed* event traffic, where the incoming events don't carry caller-authored intent.

**Delivery format.** When the loop spawns `claude --continue -p "<...>"` (or resumes an active session via the hook `additionalContext` path), the prompt is prepended to the events block:

```
<subscription.prompt>

---

<N new events>
<rendered event list>
```

If multiple subscriptions match the same delivery batch and they carry different prompts, each prompt appears once, scoped to the events it routed — i.e., the batch is rendered as grouped sections: `[prompt_A]\n\n<events that matched subscription A>\n\n[prompt_B]\n\n<events that matched B>`. A prompt-less subscription's events appear in an unlabeled trailing group. This keeps the mental model "every event arrived because of some subscription, and that subscription knows what to do with it" even when the fan-in groups differ.

**Storage.** `subscriptions` table gains a nullable `prompt TEXT` column. Config-defined subscriptions reconcile prompt value on reload just like pattern + directory.

**REST.**
- `POST /directories/<encoded>/subscriptions` — body `{pattern, prompt?}`
- `GET /directories/<encoded>/subscriptions` — returns `[{pattern, prompt, origin}, ...]`
- `GET /subscriptions` (introspection) — returns the same shape fleet-wide.

**MCP / CLI.** `subscribe` action gains an optional `prompt` argument. `unguibus subscribe <pattern> [--prompt "..."]`.

**Console.** Subscriptions view shows the prompt inline (truncated with expand) so operators can see at a glance what each subscription is asking of its cwd.

**Scope boundary.** The prompt is instruction-carrying, not templating. No variable substitution (no `{{event.type}}` etc.) — the receiving agent already has the full event bodies right below the prompt; a template system is extra mechanism for no real gain. If a future use case demands templating, revisit; don't pre-build.

**Length.** Prompts up to 4 KiB; above that, reject at the API boundary. The prompt is injected into every delivery for that subscription — a multi-kilobyte prompt multiplied across a bursty event stream is a meaningful cost. 4 KiB is generous for a "what should you do with these events" directive and well below the 1 MiB body cap.

**Reserved-namespace note.** The per-subscription prompt applies to any matching subscription regardless of event-type namespace, including `service.unguibus.*` events published by the server. A subscription to `service.unguibus.config-invalid` with a prompt "File a bug commit with the offending config snippet" is a legitimate reactive workflow.

**Supersedes / relates to.**
- Fills a gap implicit in R7 #1: directory-keyed routing decoupled the *where* of delivery from the session, but left the *what to do* as ambient context. R7 #3 closes that loop.
- Does not touch `send_system_message` (R7 #2) — that action's `message` field is already the instruction; no per-subscription prompt is applied to its deliveries.

**Rejected alternatives.**
- *Put the prompt on the event (caller-supplied at `publish_event` time).* Conflates routing intent with event content. Multiple subscribers to the same event would all receive the publisher's prompt, which may be wrong for their cwd. The cwd-owner knows what this cwd should do with matching events; the publisher often doesn't know who's subscribed.
- *Pin the prompt to the cwd globally (not per-subscription).* One cwd may subscribe to multiple unrelated patterns (a review pattern and an ops-alert pattern); a single cwd-wide prompt can't capture distinct intents.
- *Inject the prompt via a hook's `additionalContext` instead of the spawn `-p` argument.* Would require reliance on the hook layer for the new-session spawn path (which has no active session to fire a hook on). The spawn `-p` string is the single delivery path that exists in all branches.
- *Rely on CLAUDE.md in the target cwd to tell the receiver what to do with events.* Not reliable across compactions, model versions, or when the cwd's CLAUDE.md was written for a different primary task. The subscription is the right locus.
- *Support templating / variable substitution.* YAGNI. The event bodies are right there in the same delivery.

**Implementation impact.** Additive column + optional field across config/REST/MCP/CLI/service/loop delivery. Fold into the R7 #1 pivot PR so storage and REST changes land together and the receiving agents transition cleanly from the old session-id model straight to the cwd+prompt model.

---

### R7 #4 — `claude --continue` does not auto-compact; long-lived sessions rot

**Chosen: unguibus treats a cwd's resumed session as *ephemeral tenure*, not a permanent handle. When a delivery into that cwd produces no tool calls (the degradation signal, detected from the hook event stream) or the spawn hard-fails, the next delivery spawns a fresh session (`claude -p`) instead of `claude --continue`. The cwd is durable; the session behind it rotates under observed evidence, not a fixed threshold.**

**Problem.** Observed 2026-04-13: a dev agent session reached `.jsonl` size ~76 MiB after sustained R7-era event traffic. Behavior degraded well before any hard error — the agent read delivered prompts, produced no tool calls, returned passive "no action required" responses. A manual `/compact` restored productivity instantly. Investigation into `claude-code` source + upstream bug reports confirmed: **`claude -p --continue` does not auto-compact**. The entire stored transcript is loaded into context on every spawn, and once it exceeds the model's window the session hits "Prompt is too long" with no recovery path (anthropics/claude-code#14472, closed NOT_PLANNED; #23047 on `/compact` itself failing past the limit). Auto-compact at 95% is an *interactive* feature.

This breaks a load-bearing assumption of unguibus's design prior to R7: that `resume <sid>` is a stable long-term pointer to an agent instance in a cwd. It is not. The pointer has a finite lifetime proportional to transcript growth, and silently degrades in quality before it fails.

**Consequence for R7 #1.** The cwd-keyed routing pivot must decouple cwd-tenure from session-id-tenure. The server tracks a *current* session id per cwd, but MUST be willing to:
- Abandon it and spawn fresh (`claude -p`, no `--continue`) when it's past a transcript-size threshold.
- Re-probe on every delivery; never assume `--continue` will work just because it worked last time.
- Surface rollovers as `service.unguibus.session-rolled.<cwd>` events for observability.

**Detection rule (supersedes arbitrary threshold).** No fixed size / turn-count cutoff. Rotate on observed evidence that the session is dead or degraded:

- **Hard fail** — the spawn exits nonzero or stderr contains "Prompt is too long". Already recoverable in the spawn wrapper; rotate on next delivery.
- **Soft fail (degradation)** — the spawn exits clean but produces **zero tool calls** during its lifetime. Every tool invocation fires a `PreToolUse` hook that unguibus already ingests as `agent.claude.preToolUse.<sid>`. Count hook events scoped to the window between spawn-start and exit. Zero-tool-call rounds are the degradation signal. Rotate after **N consecutive zero-tool-call rounds** (start at N=2, tune from field data).

The "N consecutive" buffer guards against legitimately text-only responses (a spawn delivering a system-message that only asks "acknowledge receipt" is not a degraded session). Zero-tool-call runs are noise in small numbers; sustained zero-tool-call runs across distinct deliveries is the signal.

**Data collection.** On every rotation, record an observation row: `{cwd, old_sid, new_sid, rotated_at, transcript_size_bytes, deliveries_since_last_rotation, trigger ∈ {hard_fail, soft_fail}}`. Over weeks this builds an empirical distribution of where sessions actually die. Once the histogram has a clear mode we MAY add a proactive rotate-before-dying rule; until then the rule is purely reactive. The cost of this approach is that we lose the *last* delivery's work when a session fails mid-tenure — that's acceptable; the dev-agent observed failure mode is silence, not partial work.

**Rollover backfill.** On rotate, reset the cwd's pending-watermark to `now - 2h` before the first delivery into the fresh session. The fresh `claude -p` then receives the last 2h of pattern-matched events as its opening context — enough history for the new agent to understand what's been going on without resurrecting the entire dead transcript. The 2h window is subject to `maxEventsPerDelivery` (the cap still applies, so a noisy cwd may receive the most recent N events from the window rather than all of them). The window length is tunable per deployment via a future `[agent-loop]` config key; 2h is the default because it covers a typical work session's worth of context without pulling in stale irrelevant events.

**Evolution — predictive handoff.** The reactive rule (rotate after death is observed) is stage 1. Stage 2, unlocked once the rotation-observation histogram gives us a reliable predictor of impending death: rotate *proactively*, and before killing the outgoing session, spawn it one last time with a handoff prompt — "summarize what you've been working on, what's in flight, and what the next agent needs to know to continue." The summary output gets stored and prepended to the fresh session's first delivery alongside the 2h event backfill.

This is strictly better than reactive rollover (no lost work, no cold restart) but depends on accurate death prediction — rotating too early burns useful session context, rotating too late loses the handoff window (the dying session may not be coherent enough to summarize). We commit to the reactive stage first so we have grounded data to pick the predictive threshold; promoting to stage 2 is a separate decision.

Reactive detection is superior to predictive thresholds here because the failure is model-internal: the attention degrades before any token count crosses a fixed line. We can't know the knee from outside, so we wait for the agent to prove it crossed it.

**Rejected alternatives.**
- *Implement our own compaction pass before `--continue`.* Would require parsing + rewriting the `.jsonl` format (undocumented, private), plus making a product judgment about what to keep. Out of scope for an event-routing service.
- *Feature-request `-p /compact` upstream and wait.* Issue already closed NOT_PLANNED. Unblocks nothing.
- *Cap transcript growth by reducing delivery frequency.* Treats the symptom; doesn't fix the underlying fragility and degrades the product.
- *Kill the session at a hard turn count (e.g. every 100 events).* Wastes surviving productive context. Threshold-triggered rollover preserves the session while it's healthy and only rotates when needed.

**Relates to.**
- R7 #1 (directory-keyed routing): this decision makes R7 #1's promise of "the cwd is the routing key" literally true — the session id behind it is an implementation detail the server manages, not something callers pin to.
- R7 #3 (per-subscription prompt): per-subscription prompts become even more important when sessions rotate, because a fresh `-p` session has no prior context about *why* it's receiving these events. The prompt carries that intent across rollovers.

**Open.** Transcript path discovery (`~/.claude/projects/<encoded-cwd>/<sid>.jsonl`) is an upstream-format coupling. Mitigation: keep the size check behind a single helper in the agent-loop module so it can be swapped or stubbed if the format moves.

---

### R7 #5 — Tasks vs events: two primitives, one delivery

**Chosen: split routing into two distinct primitives. (1) *Events* — broadcast CloudEvents routed to cwds by pattern-matching subscriptions; subscriptions are **config-only** and live in `config.toml`. (2) *Tasks* — targeted messages enqueued directly to a cwd's inbox, addressed by cwd path (no pattern, no subscription). Delivery merges both sources into the single "what's new" block the receiving claude session sees.**

**Problem.** R7 #1 made cwds the durable routing key, but R7 #2 (`send_system_message` with auto-subscribe) left a leaky abstraction: the "poke this cwd" action silently created a direct DB subscription to an auto-generated `system-message.<encodedCwd>` pattern, so pokes would look like pattern-routed events in the rollup. Two concepts — *broadcast subscribe-to-events* and *direct-enqueue-to-inbox* — were crammed into a single mechanism. Cwds are human-readable now; a pattern-match routing layer for messages whose address *is* the cwd is unnecessary indirection.

Separately, dynamic (DB-stored) subscriptions made sense when `sessionId` was the routing key — no one could write a config file keyed on an identifier they wouldn't see until runtime. With cwd routing, every routing target is knowable and authorable in advance. Config should be the single declarative source of truth for who-gets-what; DB subs become a solution to a problem that no longer exists for broadcast events.

**The two primitives.**

| Primitive | Source | Routing | Storage | Use |
|-----------|--------|---------|---------|-----|
| **Event** (broadcast) | `publish_event`, connectors, hooks | Pattern match via `[[subscriptions]]` (cwd ← pattern) | Event log (append-only) | Pub/sub — connectors, hook traffic, anything a cwd "listens for" |
| **Task** (directed) | `enqueue_task` | Address = cwd (no pattern) | `directory_tasks` table | Pokes, one-shot instructions, orchestrator→worker handoffs, operator messages |

**Events.** Unchanged in most respects. Subscriptions move config-only: the `subscriptions` DB table and the `POST/DELETE /directories/:dir/subscriptions` REST routes are removed. `[[subscriptions]]` in `config.toml` is the sole declaration surface; hot-reload picks up edits within `configReloadInterval`. The R7 #3 per-subscription `prompt` field stays — it's the intent-carrying field for broadcast routes.

**Tasks.** A new first-class primitive. Each cwd has **multiple named queues**, distinguished by a `queueName` string; a task is addressed to `(directory, queueName)`. Shape:

- Storage: `directory_tasks(id INTEGER PRIMARY KEY, directory TEXT NOT NULL, queueName TEXT NOT NULL, text TEXT NOT NULL, sender TEXT, enqueuedAt TEXT NOT NULL, deliveredAt TEXT)`. Index on `(directory, queueName, deliveredAt, enqueuedAt)` for the delivery drain. Tasks are durable until delivered.
- `queueName` validation: `^[a-z][a-z0-9_]*$` (lowercase + underscore, must start with a letter, max 64 chars). Reserved: `system_message` (the channel used by `send_system_message`'s sugar; any caller may still enqueue to it directly via `enqueue_task`).
- REST: `POST /directories/<encoded>/queues/<queueName>/tasks` with body `{text, sender?}`; returns `201` with the created task. `GET /directories/<encoded>/tasks` lists undelivered tasks across all queues for the cwd (ascending by `enqueuedAt`; response includes `queueName` per row); `GET /directories/<encoded>/queues/<queueName>/tasks` scopes to one queue. `DELETE /directories/<encoded>/tasks/<id>` cancels by id (queue is implied by id).
- CLI: `unguibus enqueue-task <queueName> "<text>" [--directory <path>] [--sender <name>]` (queue name is the first positional arg, text is second; `--directory` defaults to `$PWD`). `unguibus send-system-message "<text>" [--directory <path>] [--sender <name>]` is kept as a thin sugar for `enqueue-task system_message "<text>"` — one flag translation; no separate server action.
- MCP: `enqueue_task(directory, queueName, text, sender?)`, `list_tasks(directory, queueName?)`, `cancel_task(directory, id)`.
- No pattern, no broadcast, no subscription. The address is `(directory, queueName)`.

Queues are **created implicitly on first enqueue** — there is no `create_queue` action. A cwd with no enqueues for a given name has no queue state for that name; listing returns empty; operators don't pre-declare queues in config.

**Delivery merge.** When the agent loop wakes for cwd X:
1. Gather pending events matching X's config subs (pattern-routed, watermark-filtered) — grouped by per-subscription prompt per R7 #3.
2. Drain undelivered tasks for X from `directory_tasks`, **grouped by `queueName`**, each group in `enqueuedAt` order. Mark each task `deliveredAt = now`.
3. Assemble a single prompt for `claude -p "..."`: task groups first (one block per queue name, labelled `queue: <queueName>`, each task rendered as `from <sender>: <text>` separated by `---`), then the event groups per R7 #3. The receiving session sees one coherent "what's new" prompt and doesn't need to distinguish sources, but can tell which queue each task came from.

Delivery via the in-session hook path (`additionalContext`) performs the same merge — tasks drain as a synchronous side-effect of delivery, regardless of delivery mechanism.

**`send_system_message` as sugar.** The action-level `send_system_message` is removed, but the CLI verb `unguibus send-system-message` and the MCP tool `send_system_message` are kept as thin wrappers that call `enqueue_task` with `queueName = "system_message"`. R7 #2's "auto-subscribe on send" mechanism is dropped — nothing to subscribe because tasks don't route by pattern. The channel agents have already been taught ("send a system message to poke them") continues to work unchanged in spelling, but routes through the task primitive. Callers that were hitting the old REST route `POST /directories/<enc>/system-messages` migrate to `POST /directories/<enc>/queues/system_message/tasks`; the `message` field renames to `text`.

**Dirty flag.** Enqueueing a task sets `dirty` just like `publish_event` and now-removed `subscribe`. The loop wakes, sees the task in the inbox, and delivers on the next tick. Spawn-storm containment and the watchdog apply identically to task-triggered spawns — tasks ride the same loop path as pattern-matched events.

**Introspection.**
- `/subscriptions` rollup: purely config-declared pattern-routes, no synthetic entries for tasks.
- `/queues`: continues to show `(directory, pattern)` pending-event counts. Adds parallel rows for `(directory, queueName)` showing undelivered-task counts per named queue — a cwd with tasks on three different queues renders three task rows, not one. The queues view stays one-stop for "what's waiting for which cwd."
- New `/directories/:dir/tasks` (all queues) and `/directories/:dir/queues/:queueName/tasks` (single queue) surface the inbox directly.
- Console "Queues" tab shows event queues and task queues together; a cwd with 3 pending events on one pattern and 1 task each on two queues renders 3 rows (one per queue/pattern).

**Rejected alternatives.**
- *Keep the unified mechanism; just make `send_system_message` cleaner.* The cleanup kept looking like "special-case this subscription shape." Splitting primitives explains the system better than patching one primitive to cover two jobs.
- *Tasks as events with a reserved type prefix.* Would preserve the single-table story but re-creates the "when does this event route" ambiguity. Tasks have lifecycle (delivered/cancelled) that events don't need; storing them separately keeps the event log append-only and audit-pure.
- *Keep dynamic (DB-stored) subscriptions alongside config for broadcast events.* With cwd routing, every target is knowable in advance. Dynamic subs were a workaround for session-id ephemerality; that workaround is obsolete.
- *Per-cwd task TTL.* Deferred until field data says it's needed. Undelivered tasks persist until the cwd drains them or an operator cancels them. If a cwd is abandoned, its tasks accumulate — visible in `/queues` — rather than disappearing silently.
- *Task priorities / ordering hints.* YAGNI. FIFO within a cwd; if priority becomes a real need later, add it then.

**Relates to.**
- **Supersedes R7 #2** (`send_system_message` with auto-subscribe). Migration path: drop the action entirely in the same PR that lands task queues; no compatibility shim.
- **Builds on R7 #1.** Only makes sense once cwds are durable routing keys — task-by-cwd was incoherent when cwds weren't stable.
- **Interacts with R7 #3.** The per-subscription `prompt` remains for broadcast events. Tasks carry their own text and don't use a prompt; the `text` field *is* the instruction.
- **Interacts with R7 #4.** On session rollover, undelivered tasks survive — they're in the inbox, not the event log, so the 2h event backfill doesn't touch them. A rolled-over fresh session receives any pending tasks on its first delivery.

**Implementation order (incident-mode).** Because the dev agent cannot be reliably poked without this primitive, the task queue lands as part of the R7 #1 pivot recovery rather than a follow-up. Scope: (a) `directory_tasks` table + migration wipe (no back-compat, consistent with R7 #1), (b) REST + MCP + CLI surface, (c) delivery merge in the agent loop, (d) remove `send_system_message` paths, (e) remove the DB `subscriptions` table and its REST routes. Tests pivot in the same PR.

### R7 #6 — Transcript compaction at 50 MB (claw-code parity)

**Chosen: before `claude --continue`, if the cwd's transcript `.jsonl` exceeds 50 MB, compact it in place — keep the last N messages verbatim, replace the prefix with a programmatically-generated `<summary>` block, archive the original to `.archive/`. No LLM call for the summary.**

**Problem.** R7 #4 specifies session rotation on *zero-tool-call detection* but that triggers *after* the agent has already failed. Observed 2026-04-14: a 77 MB / 25,560-entry transcript (3,947 user + 3,587 assistant + 13,601 attachment entries) on the dev cwd caused every `claude --continue` spawn to fire `SessionStart` + `UserPromptSubmit` and then exit with zero `pre-tool-use` events — the context window was saturated before the model could respond. Operator diagnosed the size and manually archived the `.jsonl`; next spawn went fresh and worked. The loop needs to do this preemptively.

**Approach — port from [`ultraworkers/claw-code`](https://github.com/ultraworkers/claw-code/blob/main/rust/crates/runtime/src/compact.rs).**

Trigger: byte-size of the `.jsonl` (not token estimate). 50 MB threshold, configurable via `[agent-loop] compactThresholdBytes` (default `50000000`).

Where: in the agent loop, just before the `claude --continue` spawn decision (§Components/Agent Loop step 5). If the target `~/.claude/projects/<encoded-cwd>/*.jsonl` file(s) total > threshold, compact, then proceed with the spawn against the rewritten transcript.

Compactor output (one file in the same path, same filename — preserving the session id):
1. **Preamble** (verbatim from claw-code, because Claude Code itself emits this exact string and agents already recognize it): `"This session is being continued from a previous conversation that ran out of context. The summary below covers the earlier portion of the conversation."`
2. **`<summary>` block**, generated from message stats:
   - Scope: total message count, breakdown by role (user / assistant / tool).
   - Tools mentioned (unique, sorted).
   - Last 3 user-role messages verbatim ("Recent user requests").
   - Inferred pending work — from assistant messages containing `ToolUse` blocks with no matching `ToolResult` in the removed prefix.
   - Key files referenced (paths extracted from tool inputs).
   - Inferred current work — last assistant text before the keep boundary.
   - Key timeline — one line per removed message: `role: <short summary>`.
3. **"Recent messages are preserved verbatim."** note when `preserveRecentMessages > 0`.
4. **"Continue the conversation from where it left off without asking the user any further questions..."** resume instruction.
5. **Last N messages** preserved as-is, where `N = preserveRecentMessages` (default **4**). Configurable via `[agent-loop] preserveRecentMessages`.

**Boundary safety.** If the first preserved message begins with a `ToolResult` block whose paired `ToolUse` is in the removed prefix, walk the keep-boundary back until the pair is intact. This is the OpenAI-compat `400: orphaned tool message` footgun — avoid by construction, not by retry.

**Re-compaction.** If the `.jsonl` already starts with a prior summary message, extract it, merge with the new summary (`"Prior compaction:"` section followed by the new compaction's sections), and use the merged summary as the new first message. Prevents context erosion across multiple compaction passes.

**Archival.** Move the pre-compaction file to `~/.claude/projects/<encoded-cwd>/.archive/<session-id>.<iso8601>.jsonl` before writing the compacted version. Never delete — the archive is the audit trail for what the agent saw.

**Emit an event on compaction.** After a successful compaction (but before the spawn), publish `service.unguibus.transcript-compacted.<encodedCwd>` with source `urn:unguibus:agent-loop` and `data`:
```json
{
  "directory": "<absolute cwd>",
  "sessionId": "<claude session id from the .jsonl filename>",
  "archivePath": "<absolute path under .archive/>",
  "beforeBytes": 73400320,
  "afterBytes": 41234,
  "messagesBefore": 25560,
  "messagesPreserved": 4,
  "priorCompactionMerged": false
}
```
This is the only signal the rest of the system (console, queries, operators) has that a compaction happened. Without it, transcripts vanish silently into `.archive/` — fine for the agent, bad for debugging a "why did the agent forget that?" complaint later. `service.unguibus.*` is server-reserved and this event type falls inside it (consistent with existing `service.unguibus.connector-failed`, `service.unguibus.spawn-failed`, etc.). Compaction *failures* emit `service.unguibus.compaction-failed.<encodedCwd>` with `{error, directory, sessionId}` and fall through to the ordinary spawn (accept the bloated transcript rather than block the loop).

**Not done via LLM summarization.** The claw-code summary is deterministic (message counts, last-N extraction, file-path grep). Good enough for continuation context and orders of magnitude cheaper. LLM-summarized compaction is a *possible* future enhancement but not the default — design goal is "fast, local, free, deterministic."

**Defaults** (configurable under `[agent-loop]`):
- `compactThresholdBytes = 50000000` (50 MB)
- `preserveRecentMessages = 4`
- `compactArchiveDir = ".archive"` (relative to the project dir under `~/.claude/projects/`)

**Keep the existing 2-hour events+tasks backfill on delivery.** Compaction rewrites the *transcript* (the `.jsonl` of prior claude turns); it does not replace the *delivery payload*. The agent loop still assembles each spawn/hand-off's `additionalContext` as: (a) **events from the last 2 hours** matching the cwd's subscriptions (pulled from the unguibus event log), (b) **undelivered tasks** from `directory_tasks` for this cwd (R7 #5), (c) the **new events** that triggered this delivery. The compacted transcript gives the agent a summary of *its own prior reasoning*; the 2h backfill gives it a summary of *the world*. They compose — one is session history, the other is domain state — and both matter after a compaction because the fresh-feeling session still needs to know what happened in the cwd while the prior messages were being summarized away.

Ordering inside `additionalContext` stays: recent-events block first (chronological, oldest → newest within the 2h window), pending-tasks block second, triggering-events block last. The compaction preamble + `<summary>` block live in the rewritten transcript, not in `additionalContext`.

**Relates to.**
- **Supersedes R7 #4's zero-tool-call rotation trigger.** Byte-size threshold fires *before* the agent fails rather than after. R7 #4's rotation can stay as a safety net for edge cases where compaction doesn't reclaim enough room (e.g. many huge attachments that don't compress via message-stat summarization), but the 50 MB check is the primary defense.
- **Builds on R7 #1.** Directory-keyed paths let us compute the project dir from the cwd deterministically (`path.replace(/\//g, "-")`).
- **Interacts with R7 #3.** The per-subscription prompt is the first user message the compacted session sees after the `<summary>` block — ensures the receiving agent still has the authored intent even after compaction.
- **Interacts with R7 #5.** The 2h event backfill and the task-queue backfill are both still delivered post-compaction; compaction does not touch `additionalContext` assembly.

**Rejected alternatives.**
- *Token-based trigger (like claw-code's default).* Needs a tokenizer; byte size is cheaper and the 50 MB / 10k tokens boundary lines up roughly for JSON-heavy transcripts. If token accuracy matters later, add a second threshold; don't replace.
- *Delete the transcript instead of compacting.* Loses all continuation context. The point of `--continue` is preserving context; a fresh `-p` spawn is the fallback, not the goal.
- *Run compaction asynchronously in a separate process.* The in-loop path is simpler and transcript writes don't race because only one claude process owns the file at a time (the loop's spawn decision).
- *LLM-summarized compaction.* Nicer prose, but costs a model call per compaction and blocks the spawn. Ship the deterministic version first; LLM upgrade is a follow-up decision (would be R7 #7 or later).

**Implementation order.** Lands after R7 #5 (task queues) — compaction is a pre-spawn wrapper around an already-stable spawn path, so no rush to interleave.

### R7 #7 — Register session pid on every hook, not just `SessionStart`

**Chosen: the hook CLI injects `body.ppid = process.ppid` on every hook dispatch, and the server calls `setSessionPid(directory, ppid)` for any hook whose body carries a numeric `ppid`. Not gated on `hookName === "SessionStart"` anymore.**

**Problem observed 2026-04-13 (incident-mode rebuild day).** The running service binary was stale — built at 17:08 PDT, before the R7 #1 directory-keyed routing pivot committed at 18:18. An interactive claude session in `/home/brooswit/Documents/Code/unguibus/designs` had fired its one-and-only `SessionStart` against that buggy binary and, for reasons lost to the stale build, `directories.pid` was never written. After the fresh binary was swapped in and the service restarted, the session's `PreToolUse` / `UserPromptSubmit` / `Stop` hooks continued firing correctly and updating `lastHookTime` — but none of them registered pid (handler logic was `if (hookName === "SessionStart") setSessionPid(...)`), so the row stayed at `pid=null`. The agent loop then matched events against the cwd's subscription, saw `pid=null`, concluded the cwd was unattended, and spawned a shadow `claude --continue -p "<events>"` on every match. That shadow claimed the events (advancing `pendingLastUpdated`), delivered them to a detached child process, and exited — by the time the real session's next hook ran `claim_pending_events`, the watermark was already past the event and the `additionalContext` came back as `"0 new events"`. The real session never saw the events it was subscribed to.

`SessionStart` only fires once per session resume. Long-lived sessions that predate a server outage/buggy-binary window had no path back to a registered pid without an explicit fresh resume — which a long-lived interactive agent cannot easily trigger on itself.

**Fix.** Every hook with a numeric `ppid` in its body triggers `setSessionPid`. Because `setSessionPid` is idempotent on an unchanged pid (early-returns at `existing?.pid === pid`) and only triggers directory takeover when the pid differs, calling it every hook is cheap and safe. The first hook after an outage self-heals the pid row; the agent loop stops spawning shadows as of that hook.

**Related changes.**
- `packages/server/src/cli/index.ts` — unconditionally set `body.ppid = process.ppid` before dispatching (previously inside the `SessionStart`-only branch).
- `packages/server/src/hooks/handler.ts` — register pid for any hook carrying `ppid`. Keep `SessionEnd` clearing it. No other hook branches change.
- Tests in `hooks/handler.test.ts` cover: non-`SessionStart` hook with ppid writes pid; idempotent re-register; differing pid on same cwd triggers takeover kill (existing coverage carries over).

**Rejected alternatives.**
- *Scan `/proc` on server startup and rebuild pid.* Cross-platform mess (`/proc` is Linux-only; macOS needs `ps`, Windows needs Win32 API). Hook-driven recovery is cheaper and portable since the recovery signal rides the existing hook plumbing.
- *Expose an admin REST route to write pid manually.* Tempting for incident recovery but violates the DESIGN.md principle that the DB is not manually poked. Self-healing from ordinary traffic is the correct shape.
- *Fire a synthetic `SessionStart` on the server's startup reconciliation.* Would require the server to know which process is which without a hook payload — a chicken-and-egg relative to the problem it's trying to solve.

**Not a design change in shape, a durability change in scope.** The design always intended pid registration; the bug was that registration only ran on a hook that fires once per resume. This decision records the scope widening so future readers don't wonder why a mutation that looks like it belongs to session lifecycle is running on every tool invocation.

**Implementation order.** Small; lands as a standalone `fix(server)` commit, independent of R7 #6 implementation. Priority: ahead of R7 #6, because R7 #6's compaction spawn logic depends on the agent loop correctly detecting live sessions via `pid` — R7 #6 should not ship with the shadow-spawn bug still live.

### R7 #8 — Rename `system_message` queue → `user_message`

**Chosen: rename the R7 #5 reserved queue from `system_message` to `user_message`. The CLI verb becomes `unguibus send-user-message`, the MCP tool becomes `send_user_message`, and `enqueue_task(directory, "user_message", text)` is the canonical enqueue call. No back-compat alias — the old name is removed in the same commit that introduces the new one, matching the R7 #1/R7 #5 "no compatibility shim" stance.**

**Problem observed 2026-04-13.** Delivered `system_message` tasks were not reliably acted upon by receiving claude sessions. In at least one incident the orchestrator enqueued a concrete directive ("Next Phase-1 item: complete `unguibus install` polish …") and the receiving session treated it as background context — no tool work, no reply, no acknowledgement. The failure mode matches R7 #3's "No response requested" bug: framing shapes behaviour. A prompt block labelled `queue: system_message` reads to a Claude model like the environment narrating its own state — passively informative, not a directive. A prompt block labelled `queue: user_message` reads like the operator just spoke, which is exactly the interaction pattern Claude is trained to respond to.

**Why the label matters.** Delivery merges tasks into a single `claude -p "<events>"` prompt (R7 #5 delivery merge). The prompt is the only thing the spawned session sees. Every token of framing is load-bearing:

- "system message" sits in the model's training as an OS-level status ping or boilerplate preamble — the kind of thing the assistant reads and does nothing with.
- "user message" sits in the model's training as direct operator input — the kind of thing the assistant responds to with tool work and a reply.

The queue name is not an internal identifier; it's rendered verbatim in the delivery prompt as `queue: <queueName>`. Changing the rendered label changes model behaviour. This is a framing fix, not a semantics change — the primitive, routing, storage, lifecycle, and REST/MCP/CLI shape are identical to R7 #5.

**Rejected alternatives.**
- *Keep `system_message` and fix the framing by editing the prompt renderer to substitute a different label.* Creates a gap between the name on the wire (REST path segment, DB row, CLI flag, MCP tool arg) and the name in the rendered prompt. Two sources of truth for the same concept; future readers have to remember the substitution. Renaming end-to-end is simpler.
- *`operator_message`, `directive`, `poke`, `inbox`.* `operator_message` is accurate but doesn't ride the assistant's "user turn" intuition the way `user_message` does. `directive` is imperative but unusual vocabulary. `poke` is the verb, not the message — the queue holds the payload, not the action. `inbox` is generic; the whole point of named queues (R7 #5) is that a cwd has *multiple* queues, so calling the distinguished one "inbox" is confusing.
- *Keep `system_message` as a named queue and add a separate `user_message` queue.* Would leave two reserved queue names for the same concept. Callers would have to remember which label produces engagement; the broken one would stay as a footgun.
- *Back-compat: accept both names, render as `user_message`.* The whole point is matching the on-the-wire name to the rendered label; accepting the old name defeats the rename. R7 #5 already set the "no compatibility shim" precedent for this family of decisions; follow it.

**Scope of the rename.**
- DB: `directory_tasks.queueName` values; no schema migration needed because R7 #5 ships with a DB wipe — any existing `system_message` rows (there are no released binaries yet) are discarded with the rest of the pre-R7-#5 schema. Post-R7-#5 deployments may contain live `system_message` rows; those are deleted in-place at the same commit (`DELETE FROM directory_tasks WHERE queueName = 'system_message' AND deliveredAt IS NULL` rolled into the migration, with delivered rows left for audit).
- REST: `POST /directories/<enc>/queues/system_message/tasks` no longer served; use `/queues/user_message/tasks`. The `queueName` path segment is caller-supplied, so the change is purely about what name the CLI/MCP sugar targets.
- CLI: `unguibus send-system-message` removed; `unguibus send-user-message` added.
- MCP: `send_system_message` tool removed; `send_user_message` tool added.
- Docs: DESIGN.md current-state refs updated to `user_message` / `send_user_message`; R7 #5 section left intact as history; this R7 #8 entry records the rename.

**Relates to.** Extends R7 #5 (same primitive, same shape, just a label change). Motivated by the same concern as R7 #3 (framing shapes model engagement).

**Implementation order.** Lands as a single `feat(server)!: rename system_message queue → user_message` commit in the project repo alongside a `docs(unguibus): R7 #8 rename system_message → user_message` commit in the designs repo. Breaking change per SemVer — no callers to migrate outside the orchestrator, so coordination cost is zero.

### R7 #9 — Directory as query parameter, not URL path segment

**Chosen: endpoints that target a cwd take `?directory=<absolute-path>` as a query parameter. The `/directories/<encodedPath>/…` path-segment convention from R7 #5 is dropped. `queueName`, task `id`, and hook-name remain path segments.**

**Problem.** R7 #5 encoded cwds as URL-encoded path segments (`/directories/%2Fhome%2Fbrooswit%2F…/queues/<name>/tasks`). In practice:
- Many HTTP proxies, load-balancers, and routing layers decode `%2F` back to `/` before the path is dispatched, splitting the cwd across segments and breaking the route match. Bun's router doesn't have this bug today, but any future deployment behind a standard reverse proxy or the addition of any middleware that does early path-normalization (a plausible Phase-2 concern) immediately does.
- `curl` from a terminal is awkward: hand-encoding `%2F` is error-prone, shell quoting rules fight with `%`, and debugging requires mental decoding of the URL.
- The URL is long and ugly in logs, which are the operator's main introspection surface.

Query strings have none of these issues: `?directory=/home/brooswit/…` passes through proxies unchanged, shells need no encoding, and logs stay readable.

**What moves, what stays.**
- **Moves to query string:** the absolute cwd path in every endpoint that routes by directory. This is `/queues/:queueName/tasks`, `/tasks`, `/tasks/:id`, `/events/pending`, `/events/pending/claim`.
- **Stays in path:** `queueName` (short, regex-constrained, no `/`), task `id` (small integer), hook-name (closed set). These have no URL-safety problems and their presence in the path communicates resource hierarchy — `/queues/<name>/tasks` reads as "the tasks collection of the named queue," which is the right mental model. The directory is not a parent resource to the queue; it's a scoping parameter that *every* inbox-shaped endpoint takes.

**Hook endpoints unchanged.** `POST /hooks/:hookName` already carries `cwd` in the body payload (it's part of Claude Code's hook stdin contract). The server extracts it from the body and routes accordingly. No query parameter needed; the body is authoritative.

**Server-side validation.** `directory` MUST be:
- present (missing → `400 {"error": "missing_directory"}`),
- absolute (`path.isAbsolute` true; relative → `400 {"error": "invalid_directory", "message": "must be absolute"}`),
- existing on disk at request time (non-existent → `404 {"error": "directory_not_found"}`),
- normalized before DB lookup (trailing slashes stripped, `..` resolved).

Pre-R7-#9 the same rules applied to the path segment after decoding; only the transport changed.

**CLI / MCP impact.** None on user-visible surface. `unguibus enqueue-task <queue> "<text>" --directory <path>` continues to work the same way — the CLI builds the URL from `--directory` and no longer needs to `encodeURIComponent` it into a path segment, just pass it as a query param. Same for the MCP tool; same for `@unguibus/console`.

**Rejected alternatives.**
- *Keep the path-segment convention; document the `%2F` gotcha.* Passes the bug to every future caller, every proxy, every middleware author. A documentation note is not a fix.
- *Move the directory to a request header (e.g. `X-Unguibus-Directory`).* Hides the scope from browser URL bars and from log-line grep, making operator introspection worse. Query strings stay visible.
- *POST body for GETs too (tunnel everything through `POST /rpc`).* Throws out REST conventions for what's fundamentally a REST-shaped API. Browsers lose cache and bookmark semantics; operators lose `curl -s /tasks?directory=…`.
- *Keep `/directories/` as a routing prefix with the path moved to query (`GET /directories/tasks?directory=…`).* The prefix carries no information once the directory moved to query — it's just noise. Drop it.

**Breaking change.** Yes — R7 #5's path shape is removed in the same commit that lands R7 #9. Matches R7 #5's own "no compatibility shim" stance. The orchestrator is the only current caller.

**Relates to.** Extends R7 #5 (routing mechanism unchanged; only the transport envelope moves). Independent of R7 #8 (queue rename), but should land together since both are breaking changes to the same endpoints and shipping them separately would double the migration churn.

**Implementation order.** Land alongside R7 #8 in the same breaking-change commit: `feat(server)!: rename system_message → user_message; move directory to query param`. BREAKING CHANGE footer enumerates both. Single minor-version bump per SemVer (or major if post-1.0); the project is pre-1.0, so a minor bump covers it.
