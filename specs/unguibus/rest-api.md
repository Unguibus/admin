# REST API

**Status:** Draft  
**Applies to:** unguibus v0.1+  
**Supersedes:** —

---

The key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY in this document are to be interpreted as described in RFC 2119 and RFC 8174.

---

## Base URL

`http://127.0.0.1:<port>` — IPv4 loopback only. IPv6 `::1` MUST NOT be bound. No authentication required.

## General constraints

**Content-type.** POST request bodies MUST be `Content-Type: application/json`. A missing or mismatched content-type MUST return `415 Unsupported Media Type`.

**Request body size.** Request bodies MUST be capped at 1 MiB. Bodies exceeding this MUST return `413 Payload Too Large`.

**Error format.** All 4xx/5xx responses MUST use `{"error": "<code>", "message": "<human-readable>"}`.

**Directory parameter.** All endpoints that target a cwd MUST accept `?directory=<absolute-path>` as a query parameter. The server MUST normalize the value on receipt (absolute, symlinks resolved, trailing slash removed). `directory` MUST resolve to an existing directory on disk; invalid paths MUST return `400`.

**Array wrapping.** All GET responses returning arrays MUST wrap them in a named object (e.g. `{"events": [...]}`) so future metadata can be added without breaking changes.

## Endpoints

| Method | Route | Success | Action |
|--------|-------|---------|--------|
| `GET` | `/` | `200` | Health check |
| `POST` | `/events` | `201` / `200` | `publish_event` |
| `GET` | `/events` | `200` | `query_events` |
| `GET` | `/events/pending?directory=<path>` | `200` | `get_pending_events` |
| `POST` | `/events/pending/claim?directory=<path>` | `200` | `claim_pending_events` |
| `POST` | `/hooks/:hookName` | `200` / `204` | Hook handler |
| `POST` | `/queues/:queueName/tasks?directory=<path>` | `201` | `enqueue_task` |
| `GET` | `/tasks?directory=<path>` | `200` | `list_tasks` (all queues) |
| `GET` | `/queues/:queueName/tasks?directory=<path>` | `200` | `list_tasks` (one queue) |
| `DELETE` | `/tasks/:id?directory=<path>` | `204` / `404` | `cancel_task` |
| `GET` | `/queues` | `200` | Introspection |
| `GET` | `/connectors` | `200` | Introspection |
| `GET` | `/subscriptions` | `200` | Introspection |
| `GET` | `/agent-status` | `200` | Introspection |
| `POST` | `/agent-loop/paused` | `204` | Set pause state |
| `GET` | `/registered` | `200` | List registered directories |

## Response shapes

### `GET /`
```json
{"status": "ok", "version": "<semver>", "uptimeSeconds": <n>}
```
`version` MUST be read from `package.json` at build time.

### `POST /events`
Request body:
```json
{"source": "<uri>", "type": "<string>", "data": {}, "id": "<string>?", "time": "<iso8601>?"}
```
Response `201` (first publish) or `200` (idempotent repeat — existing `id` supplied):
```json
{<full event fields including "id", "source", "type", "time", "publishedAt", "specversion", "datacontenttype", "data">}
```

### `GET /events`
Query params: `type`, `source`, `since`, `until`, `limit`, `offset`, `order` (all optional). `type` supports wildcards. `order`: `asc` or `desc` (default `desc`). Results ordered by `(publishedAt, id)`.
```json
{"events": [<event>, ...]}
```

### `GET /events/pending`
Query params: `directory` (required), `since` (optional ISO 8601). Self-events filtered. No cap.
```json
{"events": [<event>, ...]}
```

### `POST /events/pending/claim`
Returns structured events only (no pretty-format text). Cap: `maxEventsPerDelivery`.
```json
{"events": [<event>, ...]}
```

### `POST /hooks/:hookName`
Request body: the hook's full stdin JSON (includes `session_id`, `cwd`, `ppid`).

- Delivery hooks (`SessionStart`, `UserPromptSubmit`, `PreToolUse`, `Notification`): MUST return `200 {"additionalContext": "<formatted-text>"}`.
- Non-delivery hooks: MUST return `204`.

### `POST /queues/:queueName/tasks`
Request body: `{"text": "<string>", "sender": "<string>?"}`. `queueName` MUST match `^[a-z][a-z0-9_]*$` (max 64 chars).
```json
{"id": <n>, "queueName": "<string>", "enqueuedAt": "<iso8601>"}
```

### `GET /tasks` and `GET /queues/:queueName/tasks`
```json
{"tasks": [{"id": <n>, "queueName": "<string>", "text": "<string>", "sender": "<string>?", "enqueuedAt": "<iso8601>", "deliveredAt": "<iso8601>?"}]}
```
Ordered ascending by `enqueuedAt`.

### `DELETE /tasks/:id`
Returns `204` on success (including already-delivered or non-existent — idempotent). URL path params with special characters MUST be URL-encoded.

### `GET /queues`
Per-subscription pending-event counts and oldest-pending timestamps. Shape is implementation detail; MUST include at least `pattern`, `directory`, `pendingCount`, `oldestPendingAt` per subscription.

### `GET /connectors`
Per-connector state. MUST include: `name`, `lastRunTime`, last exit code, `consecutiveFailures`, `backoffUntil`.

### `GET /subscriptions`
All config-defined subscriptions with each directory's `lastUpdated` watermark. MUST include: `pattern`, `directory`, `lastUpdated`.

### `GET /agent-status`
```json
{
  "state": "idle" | "running",
  "currentDirectory": "<path>?",
  "dirty": <bool>,
  "paused": <bool>,
  "lastLoopTime": "<iso8601>",
  "recentCadenceMs": <n>,
  "spawn": {
    "inFlight": <n>,
    "cap": <n>,
    "deferredLastTick": <n>
  }
}
```
`lastLoopTime: null` and `recentCadenceMs: 0` are diagnostic red flags; a functional server MUST NOT ship with these values permanently null/zero.

`paused` reflects the current pause state (see `specs/unguibus/agent-loop.md §Pause state`).

### `POST /agent-loop/paused`

Request body: `{"paused": <bool>}`

Sets the agent loop's paused state. MUST persist the new value to `server_settings` so it survives restarts. Returns `204` on success.

### `GET /registered`

Returns registered directories and their current status. See `specs/unguibus/registered-directories.md` for response shape.

## Validation failures

The following MUST return `400`:
- `type` not matching the event type grammar
- `type` in the `service.unguibus.*` reserved namespace
- `specversion` ≠ `"1.0"` (if supplied)
- `datacontenttype` ≠ `"application/json"` (if supplied)
- `id` not matching the ID grammar (if supplied)
- `queueName` not matching `^[a-z][a-z0-9_]*$`
- `directory` missing, non-absolute, or non-existent on disk
