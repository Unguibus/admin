# Connectors

## Purpose

Connectors turn any shell command into an event source. They poll a command on a schedule, hash the output, and publish a CloudEvent when the hash changes. The design: if you can express "is this thing different?" as a command whose output changes when the thing changes, unguibus can route events from it.

Examples: `gh api` for GitHub state, `cat /etc/hosts` for filesystem state, a custom API poller. No connector SDK, no webhook endpoint required — just a command.

## Hash-based dedup

Connectors compare SHA-256 of stdout (stderr and exit code excluded from the hash). Only content changes trigger events — not re-running a command that returns the same output.

First run with no previous hash: no event emitted. This is intentional — on startup, the current state is not "something changed"; it's "this is the baseline." Emitting on first run would fire spurious events every time the server starts.

When a connector is removed from config and re-added with the same `name`, it starts fresh (next run = first run, no event). Renaming a connector (changing `name`) is treated as delete + add — the old state row is deleted and the new name starts fresh.

## Minimal payload

Connector events carry only the fact of change, not the content:
```json
{"hash": "<new>", "previousHash": "<old>", "at": "<iso8601>"}
```

Command output is deliberately excluded — it may be large, may contain secrets, and is often noisy. Subscribers that need it should re-run the command or query the underlying source.

## Failure handling

A connector run fails if the command exits non-zero or exceeds its timeout (default 30s). On failure: output is not hashed, stored hash unchanged, no event emitted, `lastRunTime` still advances (prevents hot-looping on a broken command). After N consecutive failures (default 3), a `service.unguibus.connector-failed.<name>` event is published so the breakage surfaces — matching sessions can alert a human or retry manually.

## Independent loop

Connectors run in their own loop, separate from the agent loop. Each completion calls `publish_event` which sets the agent loop's `dirty` flag — matching subscriptions fire immediately. Connectors don't know about subscriptions; they just publish events and let routing handle delivery.
