# Deployment

## Platform scope

Phase 1 targets Linux and macOS only. Both are POSIX and share the bulk of install, process, and path code. Windows is explicitly deferred — don't pre-branch on `process.platform === 'win32'` for behavior that doesn't exist yet. When Windows parity lands, the implementer at that time designs the branch with full context.

## Service unit

unguibus runs as a user-level background service:
- Linux: systemd user unit at `~/.config/systemd/user/unguibus.service`
- macOS: launchd agent at `~/Library/LaunchAgents/unguibus.plist`

The service unit is what makes unguibus a service the user doesn't have to think about. A server that must be launched by hand on every boot is not a product. The service unit is required in Phase 1, not deferred.

## Install flow

`unguibus install` performs four actions atomically from the user's perspective:

1. **Hooks** — append 7 hook entries to `~/.claude/settings.json` (matched by command path for idempotency; re-running does not duplicate).
2. **MCP** — register the MCP server via `claude mcp add unguibus -- <binary> mcp` (idempotent).
3. **Service unit** — generate from a template bundled in the binary, write to the platform-specific location, enable and start.
4. **Agent context** — write `~/.claude/UNGUIBUS.md` (bundled with the binary, overwritten on every install so it tracks the installed version) and wire it into `~/.claude/CLAUDE.md` (prepend `@./UNGUIBUS.md`, idempotent).

All four ship together in Phase 1. A subset is a dev install, not a product install. The agent-context step (action 4) is particularly important: without it, every fresh Claude Code session in an unrelated cwd is blind to the running service and will invent parallel mechanisms (cron, scripts, polling) instead of using unguibus.

Uninstall is the inverse: stop and remove service unit, remove MCP registration, delete `UNGUIBUS.md` and remove its `CLAUDE.md` import, remove only unguibus-owned hook entries from `settings.json`.

## Startup hook verification

On startup, the server verifies that all 7 hook entries are present in `~/.claude/settings.json` with command paths that resolve to the server's hooks directory. If any are missing, it exits with **code 2** (configuration error, not a crash) and a message pointing the user to `unguibus install`.

Running without hooks leaves the system half-broken (no watermark advancement, no watchdog signal, no event delivery to active sessions). A loud exit-2 failure turns a silent degradation into a diagnosable one.

## Hooks directory

Hook scripts are Bun/TypeScript files installed to a platform-specific location (not bundled into the binary — they need to be individually addressable as `command` paths in `settings.json`):
- Linux: `~/.local/share/unguibus/hooks/`
- macOS: `~/Library/Application Support/unguibus/hooks/`

## UNGUIBUS_HOME sandbox

`UNGUIBUS_HOME=<dir>` relocates config, DB, and hooks under one directory. Each sandbox uses its own port from its own `config.toml`, so multiple sandboxes don't conflict. Service units for sandboxes use a derived name (`unguibus-<basename>.service`) so they don't collide with the primary install.

Note: `~/.claude/settings.json` is shared. Every registered hook (primary + all sandboxes) fires on every Claude session. For full isolation, point Claude at a separate settings file; otherwise the HTTP overhead from multiple sandboxes' hooks compounds.
