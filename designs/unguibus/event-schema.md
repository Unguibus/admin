# Event Schema

## CloudEvents 1.0

unguibus uses the [CloudEvents 1.0 spec](https://cloudevents.io/) as the envelope for all events. The motivation is interoperability — CloudEvents is a CNCF standard with tooling, libraries, and broad adoption. Using it means publishers don't have to invent a wire format, and the field semantics (`id`, `source`, `type`, `time`) have well-understood meanings.

`specversion` and `datacontenttype` are protocol constants, not stored per-event. Enforcing strict non-default values at the API boundary (rejecting non-`"1.0"` `specversion`, non-`"application/json"` `datacontenttype`) prevents silent misrepresentation of the format — if a publisher sends a different spec version, the failure is immediate and visible rather than a quiet schema mismatch that surfaces later.

## publishedAt extension

unguibus adds a `publishedAt` server-side timestamp alongside the CloudEvents `time` field. The distinction matters:

- `time` is the *occurrence* time — what the event is about, caller-provided. Connectors, webhooks, and scripts often backfill past-dated events.
- `publishedAt` is the *ingestion* time — server-assigned on accept, drives delivery ordering and watermark comparisons.

Without this distinction, a backfilled event with `time = yesterday` would be silently skipped by any directory whose `lastUpdated` is already past yesterday. `publishedAt` ensures delivery order reflects insertion order, not claimed occurrence time.

## Event type grammar

Types are dot-separated strings following `<category>.<origin>.<action>.<resource...>`. Wildcards (`*`) match exactly one segment. This design encodes the routing key directly in the type string — subscription patterns filter by type using segment-level wildcards, which gives coarse-grained routing (all Slack messages: `service.slack.*`) and fine-grained routing (one specific PR: `service.github.pr-updated.unguibus.designs.104`) from a single mechanism, without a separate topic hierarchy.

The strict grammar (printable ASCII, no empty segments, no leading/trailing dots) keeps the type string safe for URLs, logs, and DB indexes.

## Reserved namespace

`service.unguibus.*` is reserved for events the server emits itself. External publishers are rejected at the API boundary. This prevents external actors from forging watchdog events, spawn-failed signals, or connector-failed notifications — which could be used to confuse the admin agent or suppress real failures.

## Source conventions

unguibus-internal publishers use `urn:unguibus:*` URNs for stable, consistent identity:
- Hooks use `urn:unguibus:hook:<cwd-encoded>` — using the cwd (not the session id) means the self-event filter (which prevents a directory from receiving its own lifecycle events) is a simple string comparison on the routing key rather than requiring session-id lookup.
- Connectors use `urn:unguibus:connector:<name>`.
- External publishers supply any valid URI-reference.

The `source` field in lifecycle events carries the cwd-encoded URN while the `type` carries the session id — they serve different purposes: `source` for routing filters, `type` for per-session audit and cross-reference.
