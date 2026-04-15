# Events

**Status:** Draft  
**Applies to:** unguibus v0.1+  
**Supersedes:** —

---

The key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY in this document are to be interpreted as described in RFC 2119 and RFC 8174.

---

## CloudEvents conformance

Events MUST conform to the [CloudEvents 1.0 specification](https://cloudevents.io/).

The following fields are required on every event:

| Field | Constraint |
|-------|-----------|
| `specversion` | MUST be the string `"1.0"` |
| `id` | See §Event ID below |
| `source` | MUST be a valid URI-reference per CloudEvents 1.0 |
| `type` | See §Event type grammar below |
| `time` | MUST be an ISO 8601 timestamp if present; MAY be omitted (server fills with `now`) |
| `datacontenttype` | MUST be `"application/json"` if present; MAY be omitted (server treats as `"application/json"`) |
| `data` | MUST be a JSON object if present |

`POST /events` MUST reject (HTTP 400) any request that supplies `specversion` ≠ `"1.0"` or `datacontenttype` ≠ `"application/json"`, logging the submitted values.

`specversion` and `datacontenttype` MUST NOT be stored per-event; they MUST be re-added to event responses at the API boundary.

## publishedAt extension

The server MUST stamp each accepted event with a `publishedAt` field (ISO 8601, server clock, set at acceptance time). `publishedAt` MUST be returned as a top-level key alongside CloudEvents envelope fields in all API responses (`POST /events`, `GET /events`, `GET /events/pending`, `POST /events/pending/claim`).

`publishedAt` drives delivery ordering and watermark comparisons. `time` is the occurrence time (for display only).

## Event ID

When the caller omits `id`, the server MUST generate a UUIDv4.

When the caller provides `id`:
- MUST be a non-empty string of 1–256 printable ASCII characters (matching `^[\x20-\x7E]{1,256}$`).
- The server MUST treat `id` as an idempotency key: re-publishing with an existing `id` MUST return the original event unchanged rather than inserting a duplicate.

## Event type grammar

Event types MUST match: `^[a-zA-Z0-9-]+(\.([a-zA-Z0-9-]+))*$`

- One or more dot-separated segments.
- Each segment: one or more alphanumeric or hyphen characters.
- Empty segments, leading/trailing dots, and non-segment characters are PROHIBITED.

`POST /events` MUST reject (HTTP 400) any event whose `type` does not match this grammar.

## Subscription pattern grammar

Subscription patterns use the same grammar as event types, with the addition of a bare `*` wildcard:

Pattern segments MUST each be either an alphanumeric/hyphen string OR the literal `*`. A `*` matches exactly one segment. Patterns MUST have the same number of segments as the type they match — `*` does not match zero or multiple segments.

`[[subscriptions]]` entries with patterns that do not satisfy this grammar MUST fail config load.

## Reserved types

The `service.unguibus.*` namespace is reserved for server-emitted events. `POST /events` MUST reject (HTTP 400) any event whose `type` begins with `service.unguibus.`.

Current server-emitted types:
- `service.unguibus.spawn-failed.<cwd-encoded>` — emitted when a directory crosses the spawn-failure threshold.
- `service.unguibus.connector-failed.<name>` — emitted when a connector crosses the consecutive-failure threshold.
- `service.unguibus.config-invalid` — emitted when a config reload fails validation.

## Source conventions

Internal publishers MUST use the following `source` URN schemes:
- **Hook scripts**: `urn:unguibus:hook:<cwd-encoded>` where `<cwd-encoded>` is the absolute cwd with `/` replaced by `-`.
- **Connectors**: `urn:unguibus:connector:<name>` (overridable per connector via `source` in config).
- **Server**: `urn:unguibus:server`.

External publishers MAY use any valid URI-reference.

## Event formatting for delivery

When events are formatted as `additionalContext` for delivery to a session, the server MUST:
- Pluralize the header: `"1 new event"` / `"N new events"`.
- Render `data` as YAML-style indent (two spaces per nesting level, arrays as `- item` entries).
- Show `time` (occurrence time) in the formatted output.
- Use the separator format shown in the design.

The formatted text is the delivery hook's responsibility; the service-layer `claim_pending_events` action returns structured events only.
