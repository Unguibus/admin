# Config

## Config file

Server config lives in a TOML file at a platform-specific location under the user's config directory. The format is TOML for human editability — operators add subscriptions and connectors directly in a text editor, not via an API. The file is small and human-readable; binary or JSON configs would add friction to the most common admin task (adding a subscription).

Config and DB paths follow OS conventions (Linux: `~/.config/`, `~/.local/share/`; macOS: `~/Library/Application Support/` for both). See the spec for exact paths.

## UNGUIBUS_HOME sandbox

Setting `UNGUIBUS_HOME=<dir>` relocates config, DB, and hook scripts under a single directory. This gives fully isolated sandboxes for tests and dev — multiple unguibus instances on one machine with different configs and DBs, no collision. Each sandbox uses its own `port` from its own `config.toml`. Hook paths in `~/.claude/settings.json` point at the sandbox's own hooks directory, so hooks automatically reach the sandbox's port.

## Config-only subscriptions (R7 #5)

Subscriptions are declared in `[[subscriptions]]` blocks in the config file and are not modifiable at runtime. The rationale: under cwd-based routing, every routing target is knowable at authoring time. An operator writing a subscription knows which directory should react to which patterns — this is a static fact about the project topology, not something that changes per-session. Dynamic subscribe/unsubscribe was a workaround for session-id ephemerality (the old design) and is no longer needed.

For one-shot messages to a specific cwd, use the task queue (`enqueue_task`) — it bypasses subscriptions entirely and delivers point-to-point.

## Hot reload

The server polls `config.toml`'s mtime every `configReloadInterval` (default 30s). Valid changes take effect without a restart. The reload is atomic: a new config is parsed and validated; if it fails, the server retains the previous valid config and emits a `service.unguibus.config-invalid` event.

Hot reload is important for an always-on local service — requiring a restart to add a subscription would break any sessions that are mid-turn. The 30s polling interval is a practical balance between "fast enough for a developer adding a subscription" and "cheap enough to run continuously."

## Config validation

Invalid configs are rejected atomically — no partial loads. The validation model is "loud fail over silent degradation": a `warnAfter >= killAfter` config doesn't silently suppress watchdog warnings; it refuses to load. A subscription to a non-existent directory fails config load rather than silently routing nowhere.

Invalid configs during a hot reload emit a `service.unguibus.config-invalid` event (visible to subscribers) and the server continues on the previously-valid config.
