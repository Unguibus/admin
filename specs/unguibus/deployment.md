# Deployment

**Status:** Draft  
**Applies to:** unguibus v0.1+  
**Supersedes:** —

---

The key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY in this document are to be interpreted as described in RFC 2119 and RFC 8174.

---

## Platform support

Phase 1 MUST support Linux and macOS. Windows is NOT supported in Phase 1.

The server MUST bind to `127.0.0.1:<port>` (IPv4 loopback only). IPv6 MUST NOT be bound.

The server MUST NOT require authentication — trust is implicit for the local user.

## Service unit

### Linux (systemd user service)

Unit file path: `~/.config/systemd/user/unguibus.service`

`unguibus install` MUST:
1. Generate the unit file from the template bundled in the binary.
2. Write it to the path above.
3. Run `systemctl --user enable --now unguibus`.

Sandbox installs MUST use a derived unit name: `unguibus-<basename-of-UNGUIBUS_HOME>.service`.

### macOS (launchd user agent)

Plist path: `~/Library/LaunchAgents/unguibus.plist`

`unguibus install` MUST:
1. Generate the plist from the template bundled in the binary.
2. Write it to the path above.
3. Run `launchctl bootstrap gui/$UID ~/Library/LaunchAgents/unguibus.plist`.

## Hooks directory

Hook scripts MUST be installed at:

| Platform | Path |
|----------|------|
| Linux | `~/.local/share/unguibus/hooks/` |
| macOS | `~/Library/Application Support/unguibus/hooks/` |

If `UNGUIBUS_HOME` is set, hooks MUST be at `$UNGUIBUS_HOME/hooks/`.

## Install flow

`unguibus install` MUST perform all four of the following actions, in any order:

1. **Hooks.** Read `~/.claude/settings.json`; append the 7 hook entries. Match existing entries by command path to avoid duplicates. Write back.
2. **MCP registration.** Run `claude mcp add unguibus -- <binary> mcp` (idempotent).
3. **Service unit.** Generate and install the platform-appropriate service unit; enable and start.
4. **Agent context.** Write `~/.claude/UNGUIBUS.md` (overwrite; content bundled with binary). In `~/.claude/CLAUDE.md`: if the file does not exist, create it containing only `@./UNGUIBUS.md`; if it exists, prepend `@./UNGUIBUS.md` (idempotent — do not duplicate if the line is already present).

All four actions MUST ship in Phase 1. Shipping a subset is a dev install, not a product install.

## Uninstall flow

`unguibus uninstall` MUST:

1. Stop and disable the service unit; remove the unit file.
2. Run `claude mcp remove unguibus`.
3. Delete `~/.claude/UNGUIBUS.md`; remove the `@./UNGUIBUS.md` line from `~/.claude/CLAUDE.md` (leave the rest of the file intact; delete `CLAUDE.md` if it would be empty).
4. Remove from `~/.claude/settings.json` only hook entries whose command path resolves to the unguibus hooks directory. All other hooks MUST be left intact.

## Startup hook verification

On startup, the server MUST verify that all 7 hook entries are present in `~/.claude/settings.json` with command paths that resolve to the current hooks directory (respecting `UNGUIBUS_HOME`).

If any are missing, the server MUST exit with **code 2** and print a message directing the user to run `unguibus install`.

Exit code 2 (not 1) is required to distinguish configuration error from a crash.

## UNGUIBUS_HOME override

When `UNGUIBUS_HOME=<dir>` is set:
- Config MUST be at `$UNGUIBUS_HOME/config.toml`
- DB MUST be at `$UNGUIBUS_HOME/unguibus.db`
- Hooks MUST be at `$UNGUIBUS_HOME/hooks/`

`unguibus install` MUST respect `UNGUIBUS_HOME` and write hook paths and service unit referencing the override locations. Each sandbox instance uses its own `port` from its own `config.toml`.

## Binary conventions

`unguibus --version` MUST print the semver string from `package.json`.  
`unguibus --help` MUST print usage.
