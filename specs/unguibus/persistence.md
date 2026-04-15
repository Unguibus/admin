# Persistence

**Status:** Draft  
**Applies to:** unguibus v0.1+  
**Supersedes:** —

---

The key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY in this document are to be interpreted as described in RFC 2119 and RFC 8174.

---

## Database location

The database MUST be located at:

| Platform | Path |
|----------|------|
| Linux | `~/.local/share/unguibus/unguibus.db` |
| macOS | `~/Library/Application Support/unguibus/unguibus.db` |
| Windows | `%LOCALAPPDATA%\unguibus\unguibus.db` |

If `UNGUIBUS_HOME` is set, the database MUST be at `$UNGUIBUS_HOME/unguibus.db`.

The server MUST create the database file and its parent directories if they do not exist on startup.

## Schema

### `events` table

| Column | Type | Notes |
|--------|------|-------|
| `id` | TEXT PK | Caller-supplied or server-generated UUIDv4 |
| `source` | TEXT | CloudEvents `source` |
| `type` | TEXT | CloudEvents `type` |
| `time` | TEXT | ISO 8601 occurrence time |
| `publishedAt` | TEXT | ISO 8601 server ingestion time |
| `data` | TEXT | JSON object |

MUST have an index on `(type, publishedAt)` for delivery queries.  
MUST have an index on `(publishedAt)` for retention and history ordering.

### `directory_tasks` table

| Column | Type | Notes |
|--------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `directory` | TEXT | Absolute normalized path |
| `queueName` | TEXT | Matches `^[a-z][a-z0-9_]*$`, max 64 chars |
| `text` | TEXT | Task content |
| `sender` | TEXT | Nullable attribution |
| `enqueuedAt` | TEXT | ISO 8601 |
| `deliveredAt` | TEXT | ISO 8601; NULL until delivered |

### `directory_state` table

| Column | Type | Notes |
|--------|------|-------|
| `directory` | TEXT PK | Absolute normalized path |
| `lastUpdated` | TEXT | ISO 8601 watermark |
| `pendingLastUpdated` | TEXT | Nullable staging watermark |
| `pid` | INTEGER | Nullable active process pid |
| `lastHookTime` | TEXT | ISO 8601; nullable |
| `pendingWarning` | INTEGER | Boolean (0/1) |
| `spawnFailures` | INTEGER | Default 0 |
| `spawnBackoffUntil` | TEXT | ISO 8601; nullable |
| `lastKnownSessionId` | TEXT | Nullable; informational only |

Directory rows MUST be created on first reference (config subscription load, task enqueue, or hook arrival). Directory rows MUST NOT be deleted while they hold undelivered tasks or are referenced by a config subscription.

### `connector_state_v2` table

Replaces the former `connector_state` table. Keyed by connector `id` (UUID) rather than `name`, so renaming a connector does not reset its state.

| Column | Type | Notes |
|--------|------|-------|
| `id` | TEXT PK | Connector UUID from config |
| `previousHash` | TEXT | Nullable hex-encoded SHA-256 |
| `lastRunTime` | TEXT | ISO 8601; nullable |
| `consecutiveFailures` | INTEGER | Default 0 |

### `registered_directories` table

| Column | Type | Notes |
|--------|------|-------|
| `directory` | TEXT PK | Absolute normalized path |
| `registeredAt` | TEXT | ISO 8601 |

Rows MUST be created when a `[[registered]]` config entry is loaded. Rows MUST be removed when the entry is removed from config AND the directory has no undelivered tasks and no active pid.

### `server_settings` table

Key-value store for persistent server state that must survive restarts.

| Column | Type | Notes |
|--------|------|-------|
| `key` | TEXT PK | Setting name |
| `value` | TEXT | JSON-encoded value |

Current keys:
- `paused` — boolean; whether the agent loop is paused. Defaults to `false` if absent.

### `subscription_watermarks` table

Per-pattern watermarks for fine-grained delivery tracking (reserved for future use; table exists in schema).

| Column | Type | Notes |
|--------|------|-------|
| `directory` | TEXT | Part of PK |
| `pattern` | TEXT | Part of PK |
| `lastUpdated` | TEXT | ISO 8601 watermark |

## Directory normalization

Before storage or lookup, paths MUST be normalized: resolved to absolute, symlinks resolved, trailing slash removed. Two config entries pointing to the same underlying directory via different spellings MUST collapse to a single row.

## Watermark semantics

`lastUpdated` is the directory-level watermark. Events with `publishedAt ≤ lastUpdated` MUST NOT be delivered to the directory.

`pendingLastUpdated`, when set, takes precedence over `lastUpdated` for delivery queries: the effective watermark is `max(lastUpdated, pendingLastUpdated)`.

The agent loop MUST set `pendingLastUpdated = now` before spawning a session for a directory. The `Stop` hook MUST commit `pendingLastUpdated` to `lastUpdated` and clear `pendingLastUpdated` atomically. If `pendingLastUpdated` is already null, `Stop` MUST be a no-op.

## Retention

The server MUST run a retention sweep on startup and every `pruneInterval` thereafter. The sweep MUST:

1. Delete events where `publishedAt < now - defaultTTL`.
2. Delete `directory_tasks` rows where `deliveredAt IS NOT NULL AND deliveredAt < now - defaultTTL`.
3. Delete `connector_state_v2` rows whose `id` is no longer present in the current config.
4. Delete `directory_state` rows that are ALL of: not referenced by any config subscription, have no undelivered tasks (`deliveredAt IS NULL`), have `pid IS NULL`, and have `lastHookTime < now - directoryTTL` (or `lastHookTime IS NULL`).
