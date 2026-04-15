# Config

**Status:** Draft  
**Applies to:** unguibus v0.1+  
**Supersedes:** —

---

The key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY in this document are to be interpreted as described in RFC 2119 and RFC 8174.

---

## Config file location

| Platform | Path |
|----------|------|
| Linux | `~/.config/unguibus/config.toml` |
| macOS | `~/Library/Application Support/unguibus/config.toml` |
| Windows | `%APPDATA%\unguibus\config.toml` |

If `UNGUIBUS_HOME` is set, config MUST be at `$UNGUIBUS_HOME/config.toml`.

## Schema and defaults

```toml
[server]
port = 47666
loopInterval = "3s"
backoffFactor = 1.0
maxEventsPerDelivery = 50
configReloadInterval = "30s"
connectorTickInterval = "1s"
connectorShutdownTimeout = "5s"

[agent-loop]
fastExitThreshold = "5s"
maxConcurrentSpawns = 4
spawnFailureThreshold = 3

[retention]
defaultTTL = "48h"
directoryTTL = "30d"
pruneInterval = "5m"

[watchdog]
warnAfter = "20m"
killAfter = "30m"

[[subscriptions]]
pattern = "<type-pattern>"
directory = "<absolute-path>"
# prompt = "<optional custom prompt prefix>"

[[connectors]]
name = "<unique-name>"
command = "<shell-command>"
interval = "<duration>"
# timeout = "30s"
type = "<event-type>"
# source = "urn:unguibus:connector:<name>"
```

All fields not present in the config file MUST be filled with the defaults shown above.

## Duration grammar

Duration strings MUST match: one or more `<number><unit>` pairs concatenated, where `<unit>` is one of: `ns`, `us`, `µs`, `ms`, `s`, `m`, `h`, `d` (= 24h), `w` (= 7d). Examples: `"30s"`, `"1h30m"`, `"48h"`. The unit `y` is NOT supported (calendar-dependent).

Duration fields: all `[server]`, `[agent-loop]`, `[retention]`, `[watchdog]`, and per-connector `interval`/`timeout`.

## Validation rules

The server MUST reject a config (refusing to start on cold boot, retaining previous config on hot reload) if any of the following are violated:

1. **Watchdog ordering.** `warnAfter` MUST be strictly less than `killAfter`.
2. **Duration grammar.** Every duration field MUST parse successfully under the grammar above.
3. **Type grammar.** Every `[[subscriptions]].pattern` MUST match the subscription pattern grammar (see `specs/unguibus/events.md`). Every `[[connectors]].type` MUST match the event type grammar.
4. **Connector name grammar.** `[[connectors]].name` MUST match `^[a-zA-Z0-9-]+$`.
5. **Connector name uniqueness.** All `[[connectors]]` names MUST be unique within the config.
6. **Subscription directory.** Every `[[subscriptions]].directory` MUST be a non-empty string resolving to an existing directory on disk, normalized before use.
7. **Spawn containment knobs.** `maxConcurrentSpawns` and `spawnFailureThreshold` MUST be positive integers. `fastExitThreshold` MUST be a non-negative duration.
8. **Port conflicts.** If the configured port is already in use, the server MUST fail immediately with a clear error.

When a config fails validation on hot reload, the server MUST emit a `service.unguibus.config-invalid` event with the validation error in `data`, and MUST continue running against the previously-valid config.

## Hot reload

The server MUST poll `config.toml`'s mtime every `configReloadInterval`. When the mtime has changed, the new config MUST be parsed and validated before any changes take effect.

On a valid new config, changes MUST be applied as follows:

| Change | Behavior |
|--------|----------|
| `[[subscriptions]]` added | New directory row created with `lastUpdated = now`; `dirty` set so loop wakes immediately |
| `[[subscriptions]]` removed | Loop cache refreshed on next dirty pass; no events retroactively removed |
| `[[connectors]]` added | Connector starts running on next connector tick |
| `[[connectors]]` removed | Connector stops after in-flight run finishes; state row deleted |
| `[[connectors]]` command/interval/type changed | Applied on next tick; stored hash preserved |
| `[[connectors]]` name changed | Treated as remove + add (state row deleted, new name starts fresh) |
| `port` | Change MUST be ignored with a logged warning; requires server restart |
| All other scalar/duration fields | MUST be applied immediately (hot) |
