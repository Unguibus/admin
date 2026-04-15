# Claude Hooks

**Status:** Draft  
**Applies to:** unguibus v0.1+  
**Supersedes:** —

---

The key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY in this document are to be interpreted as described in RFC 2119 and RFC 8174.

---

## Hook set

unguibus MUST register exactly 7 hooks in `~/.claude/settings.json`:

| Hook name | Type | Awaited? |
|-----------|------|----------|
| `SessionStart` | Delivery + state | Yes |
| `SessionEnd` | State | Yes |
| `Stop` | State | Yes |
| `PreToolUse` | Delivery | Yes |
| `PostToolUse` | Lifecycle only | No (fire-and-forget) |
| `Notification` | Delivery | Yes |
| `UserPromptSubmit` | Delivery | Yes |

`PermissionRequest` MUST NOT be registered (never fires in non-interactive `-p` mode).

## Combined endpoint

Each hook MUST make exactly one HTTP call: `POST /hooks/:hookName` with body = the hook's full stdin JSON.

The server MUST perform all work in a single request in this order:
1. Resolve the directory row by normalizing `cwd` from the body (creating the row if needed).
2. Update `lastHookTime` and `lastKnownSessionId`.
3. Publish the lifecycle event.
4. For delivery hooks: call `claim_pending_events` (which also clears `pendingWarning` atomically with the watermark advance) and format the pretty text.

Delivery hooks MUST return HTTP `200 {"additionalContext": "<formatted-text>"}`.  
Non-delivery hooks MUST return HTTP `204`.

## Timeout

All hook HTTP calls MUST use a hard 500ms `AbortSignal.timeout`. If the server is unreachable or exceeds 500ms, the hook MUST fail silently — Claude's turn MUST continue unblocked.

## Pid injection

The hook CLI script MUST inject `body.ppid = process.ppid` on every dispatch (not only `SessionStart`). The server MUST call `setSessionPid(directory, ppid)` for any hook body carrying a numeric `ppid`. `setSessionPid` MUST trigger directory takeover (see `specs/unguibus/agent-loop.md §Directory takeover`) when the stored `pid` differs from the incoming one, and MUST be idempotent when the pid is unchanged.

Requires Bun ≥ v1.1.39 (earlier versions return `0` for `process.ppid` on Windows).

## Lifecycle events

Each hook MUST publish a corresponding lifecycle event:

| Hook | Event type |
|------|-----------|
| `SessionStart` | `agent.claude.session-start.<sessionId>` |
| `SessionEnd` | `agent.claude.session-end.<sessionId>` |
| `Stop` | `agent.claude.stop.<sessionId>` |
| `PreToolUse` | `agent.claude.pre-tool-use.<sessionId>` |
| `PostToolUse` | `agent.claude.post-tool-use.<sessionId>` |
| `Notification` | `agent.claude.notification.<sessionId>` |
| `UserPromptSubmit` | `agent.claude.user-prompt-submit.<sessionId>` |

CloudEvents `source` MUST be `urn:unguibus:hook:<cwd-encoded>`.

The lifecycle event MUST be published before `claim_pending_events` runs (for delivery hooks).

## Session state changes

**`SessionStart`**: MUST register `pid` (via `setSessionPid`, which triggers takeover if needed).

**`SessionEnd`**: MUST clear `pid` on the directory row.

**`Stop`**: If `pendingLastUpdated` is set, MUST set `lastUpdated = pendingLastUpdated` and clear `pendingLastUpdated` atomically. If `pendingLastUpdated` is already null, MUST be a no-op.

## Event delivery

Delivery hooks MUST call `claim_pending_events(directory)` which:
1. Selects events matching the directory's subscriptions since `max(lastUpdated, pendingLastUpdated)`.
2. Filters out self-events (`source = "urn:unguibus:hook:<cwd-encoded>"` for the same cwd).
3. Caps at `maxEventsPerDelivery`.
4. Atomically advances `pendingLastUpdated` to the last returned event's `publishedAt`.
5. Atomically clears `pendingWarning` (if set).
6. Returns structured events.

The delivery hook endpoint MUST format the returned events as pretty text and return it as `additionalContext`. Subsequent delivery hooks in the same turn see the already-advanced watermark and MUST only fetch events newer than it — preventing double delivery.

## Fire-and-forget (PostToolUse)

`PostToolUse` MUST dispatch `POST /hooks/PostToolUse` without awaiting the response. The request MUST still use `AbortSignal.timeout(500)` as a ceiling. The promise MUST be intentionally unawaited.

## Failure handling

All hooks MUST fail silently when the server is unreachable. Self-healing properties:

| Hook failure | Recovery |
|---|---|
| `SessionStart` fails | Loop may see `pid=null`, spawn shadow; directory takeover resolves it |
| `Stop` fails | `lastUpdated` not committed; events re-deliver next cycle (at-least-once) |
| `SessionEnd` fails | Loop sees dead pid on next pass; proceeds normally |
| Delivery hook fails before `claim` | No `additionalContext`; watermark not advanced; delivered on next hook or loop cycle |

**Known loss window:** if a delivery hook successfully calls `claim_pending_events` (watermark advances) but crashes before returning `additionalContext`, those events are lost to that session. This window is narrow and treated as acceptable at-least-once degradation.

## Coexistence

`unguibus install` MUST append its 7 hook entries alongside existing entries, matched by command path for idempotency. Re-running MUST NOT duplicate entries. `unguibus uninstall` MUST remove only entries whose command path resolves to the unguibus hooks directory.
