# Claude Hooks

## Three purposes

unguibus's Claude hooks serve three distinct roles:
1. **Lifecycle events** — publish a corresponding `agent.claude.*` event for every hook that fires, giving the event log a record of session activity.
2. **Session state management** — `SessionStart` registers the pid and triggers directory takeover; `Stop` commits the watermark; `SessionEnd` clears the pid.
3. **Event delivery** — delivery hooks (`SessionStart`, `UserPromptSubmit`, `PreToolUse`, `Notification`) call `claim_pending_events` and inject matched events as `additionalContext`.

## Combined endpoint

Each hook makes a single HTTP call (`POST /hooks/:hookName`) that does all three in one roundtrip. The motivation: the hook's time budget is shared with Claude's turn; every additional roundtrip subtracts from the user experience. Combining publish + state update + claim into a single request keeps the budget tight regardless of how much the server does internally.

## 500ms timeout

All hook HTTP calls use a hard 500ms `AbortSignal.timeout`. The localhost roundtrip is typically <10ms; 500ms accommodates GC pauses and transient load without being perceptible to the user. If the server is slow or unreachable, the hook fails silently — Claude's turn continues unblocked. The system self-heals: missed watermark commits re-deliver on the next cycle; missed pid registrations self-correct when the next hook fires.

## Fire-and-forget for PostToolUse

`PostToolUse` has no delivery role and no critical state effects, so its hook script dispatches the POST without awaiting the response. This costs nothing in the steady state; if the server is slow, `PostToolUse` doesn't block the tool result being handed back to Claude.

## Self-event filter

Events published by a cwd's own hook scripts (`source = "urn:unguibus:hook:<cwd-encoded>"`) are filtered out of that cwd's delivery. Without this, a `PreToolUse` hook that publishes a lifecycle event would immediately see that event on its next `claim_pending_events` call — a feedback loop that re-delivers a session's own activity back to itself indefinitely. The filter breaks the loop at the claim boundary.

## Pid registration on every hook

The hook CLI script injects `process.ppid` on every dispatch (not just `SessionStart`). The server calls `setSessionPid` for any hook body with a numeric `ppid`. This is self-healing: sessions that started while the server was down or misbehaving (and never had a `SessionStart` succeed) will re-register their pid on the next hook that fires. Without this, the agent loop would see `pid=null` for an actually-live session and spawn a shadow process.

## Failure handling philosophy

Hooks fail silently when the server is unreachable. The system is designed around at-least-once delivery rather than exactly-once: most failure modes produce re-delivery on the next cycle rather than data loss. The one known loss window — a delivery hook that successfully claims events but crashes before returning `additionalContext` — is narrow, bounded, and acceptable for a localhost tool where the events remain visible in `query_events` for the full TTL.

## Hook scope

All 7 hooks (`SessionStart`, `SessionEnd`, `Stop`, `PreToolUse`, `PostToolUse`, `Notification`, `UserPromptSubmit`) are registered via `unguibus install`. `PermissionRequest` is excluded because it never fires in `-p` (non-interactive) mode. `--bare` sessions skip hooks entirely and are unsupported for unguibus-tracked sessions.

unguibus hooks coexist with any other hooks in `~/.claude/settings.json` — they're non-blocking and compose safely per Claude's hook model. Uninstall removes only entries whose command path resolves to the unguibus hooks directory.
