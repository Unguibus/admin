# Connectors

## Purpose

Connectors turn external data sources into events. They poll on a schedule and publish a CloudEvent when output changes. The design: if you can express "is this thing different?" through a provider, unguibus can route events from it.

## Provider model

Rather than a raw shell command, connectors declare a `provider` type with typed parameters. This gives structured, validated config (no shell escaping, no ambiguity), and lets each provider handle auth, retry, and formatting in a first-class way.

Built-in providers:
- **`github`** — uses the `gh` CLI for authenticated GitHub API calls. Auth is delegated to `gh`, so no token management in unguibus config.
- **`http`** — uses `curl` for arbitrary HTTP endpoints. Suitable for REST APIs and webhooks.
- **`shell`** — wraps an arbitrary shell command. Escape hatch for anything the built-in providers don't cover.

The explicit provider list (rather than a plugin system) was chosen to keep the surface area bounded and auditable. Plugins were considered and rejected — see `ideas/` if that's referenced there.

## Identity: UUID, not name

Connector identity is a UUID `id` field, not the `name`. This decouples display from identity:
- Renaming a connector (`name` change) does not affect state continuity — the UUID is the key in `connector_state_v2`.
- The `name` is display-only: shown in the console, used in event type suffixes, referenced in `service.unguibus.connector-failed.<name>` events.

## Hash-based dedup

Same as before: SHA-256 of the provider's output. First run with no previous hash emits no event (establishes baseline). Only content changes trigger events.

## Minimal payload

Connector events carry only the fact of change:
```json
{"hash": "<new>", "previousHash": "<old>", "at": "<iso8601>"}
```

Provider output is deliberately excluded — it may be large, contain secrets, or be noisy. Subscribers that need the content re-query the source.

## Failure handling

A connector run fails if the provider exits non-zero or exceeds `timeout`. On failure: output is not hashed, stored hash unchanged, no event emitted, `lastRunTime` still advances (prevents hot-looping). After N consecutive failures (`DEFAULT_FAILURE_THRESHOLD = 3`, not a config key — distinct from the agent loop's `spawnFailureThreshold`), a `service.unguibus.connector-failed.<name>` event is published.

## Independent loop

Connectors run in their own loop, separate from the agent loop. Each successful publish calls `publish_event` which sets the agent loop's `dirty` flag — matching subscriptions fire immediately.
