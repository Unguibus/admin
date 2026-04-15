# Connectors

**Status:** Draft  
**Applies to:** unguibus v0.1+  
**Supersedes:** —

---

The key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY in this document are to be interpreted as described in RFC 2119 and RFC 8174.

---

## Connector config

Each `[[connectors]]` entry MUST include:

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `id` | string (UUID) | Yes | Identity key; MUST be a UUIDv4; stable across renames |
| `name` | string | Yes | Display-only; MUST match `^[a-zA-Z0-9-]+$`; used in event type suffixes and failure events |
| `provider` | string | Yes | One of `"github"`, `"http"`, `"shell"` |
| `params` | object | Yes | Provider-specific; see §Providers |
| `interval` | duration | No | Default `60s` |
| `timeout` | duration | No | Default `30s` |
| `type` | string | Yes | CloudEvent type to emit on change; MUST match event type grammar |
| `source` | string | No | CloudEvents `source`; default `urn:unguibus:connector:<id>` |

`id` values MUST be unique across all connectors. `name` values MUST be unique across all connectors. Duplicate `id` or `name` values MUST fail config load.

## Providers

### `github`

Uses the `gh` CLI for authenticated GitHub API calls.

```toml
[params]
endpoint = "<gh-api-path-or-url>"   # required; passed to `gh api <endpoint>`
```

### `http`

Uses `curl` for arbitrary HTTP requests.

```toml
[params]
url = "<url>"                        # required
method = "GET"                       # optional; default "GET"
headers = {"Authorization" = "..."}  # optional
```

### `shell`

Runs an arbitrary shell command.

```toml
[params]
command = "<shell-command>"          # required
```

## Connector loop

Connectors MUST run in a dedicated loop, independent of the agent loop.

Each iteration:
1. For each connector: if `now ≥ lastRunTime + interval`, run the provider asynchronously.
2. When a run completes: see §Run completion.
3. Sleep `connectorTickInterval` (default `1s`) and repeat.

On server shutdown (SIGTERM/SIGINT): MUST stop scheduling new runs; MUST wait for in-flight runs up to `connectorShutdownTimeout` (default `5s`); then exit.

## Run completion

When a connector run completes:

1. **Failure check.** If the provider exited non-zero OR exceeded `timeout`: MUST NOT hash output, MUST NOT change stored hash, MUST NOT emit event. `lastRunTime` MUST still update. See §Failure handling.

2. **Hash.** Compute SHA-256 of stdout bytes only (stderr and exit code excluded).

3. **First run.** If no previous hash (`previousHash IS NULL`): MUST NOT emit event. Store hash. Update `lastRunTime`.

4. **No change.** If new hash equals stored hash: MUST NOT emit event. Update `lastRunTime`.

5. **Change detected.** Publish via `publish_event`:
   - `type`: connector's configured `type`
   - `source`: connector's configured `source` (default `urn:unguibus:connector:<id>`)
   - `data`: `{"hash": "<new-hex>", "previousHash": "<old-hex>", "at": "<iso8601-now>"}`
   - Update stored hash and `lastRunTime`.

`publish_event` MUST set the agent loop's `dirty` flag.

## Failure handling

A run fails if the provider exits non-zero or exceeds `timeout`.

On failure:
- MUST increment the consecutive failure counter.
- MUST NOT change the stored hash.
- MUST update `lastRunTime`.
- If consecutive failures ≥ `DEFAULT_FAILURE_THRESHOLD` (hardcoded `3`; not a config key — distinct from `spawnFailureThreshold` in `[agent-loop]`): MUST publish `service.unguibus.connector-failed.<name>` with the exit code and last 4 KiB of stderr.

On next successful run: MUST reset the consecutive failure counter to 0.

## State lifecycle and identity

Connector state is keyed by `id` (UUID) in `connector_state_v2`. The `name` field is display-only and may change freely without affecting state continuity.

- **Added to config**: starts fresh (no previous hash; next run = first run, no event).
- **Removed from config**: MUST stop after in-flight run completes; state row in `connector_state_v2` MUST be deleted.
- **`name` changed**: state continues uninterrupted — `id` is unchanged.
- **`id` changed**: treated as remove + add; old state row deleted; new `id` starts fresh.
- **`command`/`interval`/`type` or provider `params` changed**: applies on next tick; stored hash preserved.
