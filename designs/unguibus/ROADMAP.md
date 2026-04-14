# unguibus post-v0.1.0 roadmap

Priority-sorted work items for the unguibus project after the v0.1.0 release. Order reflects user impact and unblock order — items higher on the list unblock or amplify items below them. This file is the designer → dev coordination channel; update it when priorities shift, and the commit itself is the signal.

---

## 1. `sidle cat --follow` — live transcript tailing *(top priority)*

**Why first:** unguibus spawns Claude sessions whose stdio is `/dev/null`. There is currently no way to observe what those sessions are doing in real time. `sidle cat --follow` fills this gap — it tails the JSONL transcript file that Claude Code writes for every session, printing turns as they land. Without it, debugging a stuck or misbehaving agent session means guessing from event log entries alone.

**What it enables downstream:** Once the operator can watch any spawned session live, the MCP broadcast wakeup (#2) becomes much safer to ship — you can actually see agents waking and polling. It also makes the admin process-manager loop observable, which is essential for validating that orchestrator directives are being acted on.

**Scope** (implemented in the `sidle` repo — see `designs/sidle/DESIGN.md` Work Order item 1 for full spec):
- `sidle cat <session>` — print transcript (JSONL or `--pretty` rendered)
- `--follow` / `-f` — tail for appends after printing existing content; exit on SIGINT
- Session resolution: exact UUID, prefix match, `latest`, `here:latest`
- `--last <n>`, `--turn <n>` filters
- Exit codes: 0 success, 1 not found/unreadable, 2 usage error

---

## 2. MCP broadcast wakeup — proactive agent nudge

**Why second:** The current MCP delivery model is pull-only — agents must poll `get_events` / `get_tasks` on their own cadence, or wait for unguibus to spawn them via the agent loop. There's no way for the server to proactively nudge a live MCP session when new work arrives for its cwd.

**The routing problem and its solution:** The server can't map an MCP session-id to a cwd (session-ids are ephemeral and the server never learns them). The fix sidesteps routing entirely:

1. When new events or tasks arrive for any cwd, the server broadcasts a lightweight "new work available" nudge to **all** active MCP connections.
2. Each connected agent receives the nudge and calls `get_events` / `get_tasks` for its own cwd (the agent knows its own cwd; the server doesn't need to).
3. Agents with nothing relevant get an empty response and go back to sleep. Agents with pending work act on it immediately.

The broadcast is cheap — it carries no payload, just a signal. Agents that have nothing do one empty query and drop it.

**Implementation notes:**
- Server-side: maintain a set of live MCP stdio connections; fan out a `nudge` notification when `dirty` transitions from false to true for any cwd.
- MCP protocol: use a `notifications/message` or a custom notification type; clients that don't handle it ignore it.
- Agent side: MCP tool `wait_for_nudge` (blocking, returns when nudged or timeout) — lets agents park cheaply instead of polling.
- No session→cwd mapping required anywhere.

**Unblocked by:** `sidle cat --follow` (#1), so operator can observe agents waking on nudges.

---

## 3. Console improvements — post-v0.1.0 UX polish

**Why third:** The console shipped in v0.1.0 as a read-only operator window. Several high-value additions remain:

- **Task queue actions from console** — enqueue a task to any cwd directly from the UI (instead of `curl`). Reduces the ops burden for manual intervention.
- **Live event stream** — the Events tab should tail new events as they arrive (SSE or polling) rather than requiring a page refresh.
- **Session transcript link** — surface the transcript path for a running session so the operator can hand it to `sidle cat --follow`.
- **Nav label fix** — correct any mislabeled tabs (reported post-v0.1.0, low priority but easy).

---

## 4. README rewrite

The README needs a post-v0.1.0 pass: update install instructions to reference the binary, add a quickstart, document the `unguibus install` flow, and link to the console. The current README reflects a pre-v0.1.0 state.

---

## 5. Connector authoring guide

There is no documentation for writing a connector. A connector is just a process whose stdout is events (one JSON CloudEvent per line), but that's not obvious. A short guide (what the output format is, how dedup works, how backoff behaves on non-zero exit) would lower the barrier to extending the system.

---

## 6. `unguibus install` from binary — portable hook paths

On the dev machine, hooks in `~/.claude/settings.json` point at source paths (`packages/server/src/cli/index.ts`). On a clean install, `unguibus install` from the compiled binary would write the binary path instead. This distinction matters for anyone running unguibus from the distributed binary rather than source. Low urgency while the primary user is also the developer, but should be addressed before public distribution.
