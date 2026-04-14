# Pluggable delivery actions

**Status:** sketch

Today when a subscription matches an event, the delivery path is hard-coded: unguibus spawns `claude --resume <sessionId>` and lets hooks feed the event through `additionalContext`. That's the only thing a subscription can *do* in response to an event. This idea generalizes delivery into a typed action, with `run-claude` as the existing one and `run` as the first new one.

## Framing: Zapier-style "when this, do that"

The point of non-Claude actions is **not** to give agents more ways to act — an agent that wants to run a shell command can already shell out directly. The point is to make unguibus itself a general-purpose "when this event, do that thing" orchestrator, where Claude is one option among many.

Today wiring up "when a GitHub commit lands, post to Slack" forces the user to spawn a Claude session whose entire job is to call `curl`. That's boiling the ocean for a one-liner. With pluggable actions, the user picks `run` (or `webhook`, etc.) and skips the agent entirely — Claude is reserved for the cases that actually need judgment.

This reframes what unguibus *is*. Not "event bus for Claude sessions" but "event bus where Claude is a first-class, but not mandatory, consumer." The connector side already has this shape (any shell command can produce events); generalizing the delivery side makes the model symmetric.

## Why this might matter

- Not every event-response wants judgment. A notifier, a webhook, a log append — these are mechanical. Spawning a Claude session for them wastes tokens, latency, and context.
- Users already reach for Zapier / n8n / Huginn for this shape. Offering it natively means they don't need a second orchestrator alongside unguibus.
- Pluggable delivery mirrors the connector side: arbitrary commands in, arbitrary commands out. Makes the server a true event bus rather than a Claude-only fan-in.
- Lets users start simple (`run` a shell command) and escalate to `run-claude` only when the task actually needs an agent.

## What it might look like

Subscriptions grow an `action` field (default `"run-claude"` for backcompat):

```toml
[[subscriptions]]
pattern = "github.push.*"
action = "run"
command = "notify-send 'Push received: ${event.type}'"
```

### Action types

- **`run-claude`** (existing, default) — `claude --resume <sessionId>`, event delivered via hooks + `additionalContext`. Subscription is keyed to a session id.
- **`run`** (new) — arbitrary shell command, event delivered as env vars and/or stdin. No session, no hooks. Fire-and-forget or captured stdout depending on config.
- **Future candidates** (not committed):
  - `webhook` — POST the event to a URL.
  - `publish` — re-emit as another event (server-side pipe).
  - `log` — append to a named file, no process spawned.

Each action type is a module with a common interface: given `(event, subscriptionConfig)`, do the thing and report success/failure back to the loop (for retry/backoff tracking, same bookkeeping as connectors).

### `run` specifics

- **Inputs.** Event fields available as env vars (`UNGUIBUS_EVENT_TYPE`, `UNGUIBUS_EVENT_SOURCE`, `UNGUIBUS_EVENT_DATA_JSON`, `UNGUIBUS_EVENT_ID`, `UNGUIBUS_EVENT_TIME`). Full event as JSON on stdin.
- **Timeout.** Per-subscription or global default (same semantics as connector timeout).
- **Failure handling.** Non-zero exit counts as a failure; emit `service.unguibus.action-failed.<name>` after N consecutive failures, same as connectors.
- **Concurrency.** One instance per subscription at a time? Allow parallel runs? Open question — see below.

## Open questions

- **Naming collision.** DESIGN.md already uses "action" for API verbs (`publish_event`, `subscribe`, etc.). "Delivery action" vs "subscription action" vs "handler" — pick one before this graduates.
- **Concurrency model.** Should multiple events fire parallel `run` processes, or queue them per subscription? `run-claude` is serial-per-session by construction; `run` has no natural serialization.
- **Idempotency / retries.** `run-claude` retries at the session level (watermark-based). What's the retry contract for `run`? Do we retry on non-zero exit, or is that the user's problem?
- **Security surface.** Arbitrary shell command from config is fine (same as connectors — the user owns the config). But if integrations (see `integrations.md`) ship subscriptions with `run` actions, that's third-party code running shell commands. Same trust question as there.
- **Subscription key interaction.** `run-claude` needs a session id. `run` doesn't. Does the subscription schema fork (required-fields-depend-on-action-type), or does every subscription carry an optional session id that only `run-claude` reads?
- **Hook analogy.** A `run` action on a subscription is essentially "a connector that fires on event match instead of on a timer." Is there a unification opportunity (connector + subscription = same primitive, different trigger), or does keeping them separate better match how users think?

## Related
- `designs/unguibus/DESIGN.md` §Components/Agent Loop — today's single delivery path (spawn `claude --resume`)
- `designs/unguibus/DESIGN.md` §Components/Connectors — structural cousin (timer-triggered command execution with the same bookkeeping shape this would need for event-triggered execution)
- `ideas/unguibus/subscription-keys.md` — agent-name / directory keying is orthogonal to action type, but `run` actions sidestep the session-id question entirely
- `ideas/unguibus/integrations.md` — integrations would naturally bundle subscriptions with `run`-type actions (webhook fan-outs, notifier hooks)
