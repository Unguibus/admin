# Connectors

**Status:** Draft  
**Applies to:** unguibus v0.1+  
**Supersedes:** —

---

The key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY in this document are to be interpreted as described in RFC 2119 and RFC 8174.

---

## Connector loop

Connectors MUST run in a dedicated loop, independent of the agent loop.

Each iteration:
1. For each connector: if `now ≥ lastRunTime + interval`, run the command asynchronously.
2. When a run completes: see §Run completion.
3. Sleep `connectorTickInterval` (default `1s`) and repeat.

On server shutdown (SIGTERM/SIGINT): MUST stop scheduling new runs; MUST wait for in-flight commands up to `connectorShutdownTimeout` (default `5s`); then exit.

## Run completion

When a connector command completes:

1. **Failure check.** If the command exited non-zero OR exceeded `timeout` (default `30s`, process killed on timeout): MUST NOT hash the output, MUST NOT change the stored hash, MUST NOT emit an event. See §Failure handling. `lastRunTime` MUST still be updated.

2. **Hash.** Compute SHA-256 of stdout bytes only (stderr and exit code are excluded from the hash).

3. **First run.** If no previous hash is stored for this connector: MUST NOT emit an event. Store the hash. Update `lastRunTime`.

4. **Compare.** If the new hash equals the stored hash: MUST NOT emit an event. Update `lastRunTime`.

5. **Change detected.** Publish a `publish_event` call with:
   - `type`: the connector's configured `type`
   - `source`: the connector's configured `source` (default `urn:unguibus:connector:<name>`)
   - `data`: `{"hash": "<new-hex>", "previousHash": "<old-hex>", "at": "<iso8601-now>"}`
   - Update stored hash. Update `lastRunTime`.

`publish_event` MUST set the agent loop's `dirty` flag so matching subscriptions fire immediately.

## Failure handling

A run is a failure if the command exits non-zero OR exceeds `timeout`.

On failure:
- MUST increment the consecutive failure counter for the connector.
- MUST NOT reset the stored hash.
- MUST update `lastRunTime` (prevents hot-looping on broken commands).
- If consecutive failures ≥ `spawnFailureThreshold` (default `3`): MUST publish `service.unguibus.connector-failed.<name>` with `data` containing the exit code and the last 4 KiB of stderr (truncated if longer).

On next successful run: MUST reset the consecutive failure counter to 0.

## State lifecycle

- On connector added to config: starts fresh (no previous hash, next run = first run).
- On connector removed from config: MUST stop after in-flight run completes; state row MUST be deleted.
- On connector `command`/`interval`/`type` changed in config: applies on next tick; stored hash MUST be preserved.
- On connector renamed (name changed): treated as remove + add; old state row MUST be deleted; new name starts fresh (next run = first run).

## Config constraints

`name` MUST match `^[a-zA-Z0-9-]+$`. Names MUST be unique across all connectors in the config. Duplicates MUST fail config load.

`type` MUST match the event type grammar (see `specs/unguibus/events.md §Event type grammar`).

`timeout` defaults to `30s`. `interval` has no default and MUST be explicitly specified.
