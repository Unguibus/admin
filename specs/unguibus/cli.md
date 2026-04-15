# CLI

**Status:** Draft  
**Applies to:** unguibus v0.1+  
**Supersedes:** —

---

The key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY in this document are to be interpreted as described in RFC 2119 and RFC 8174.

---

## Binary

The CLI MUST ship as a single-file compiled binary named `unguibus`, produced by `bun build --compile`. Running the server via `bun path/to/index.ts` is a dev workaround and MUST NOT be the shipping form.

## Server discovery

The CLI MUST read `config.toml` at startup to find `port`, respecting `UNGUIBUS_HOME`. It MUST target `http://127.0.0.1:<port>`.

## Exit codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | Operation failure (server error, 4xx/5xx HTTP response, server unreachable) |
| `2` | Usage error (bad flags, missing required argument) |

## Output

All commands MUST default to human-readable output. `--json` MUST switch any command to machine-readable JSON.

`unguibus --version` MUST print the semver string.  
`unguibus --help` MUST print usage.

## Commands

```
unguibus publish <source> <type> [--data <json>] [--time <iso8601>] [--id <string>]

unguibus query
  [--type <pattern>] [--source <source>]
  [--since <time>] [--until <time>]
  [--limit <n>] [--offset <n>] [--order asc|desc]
  [--json]

unguibus enqueue-task <queueName> "<text>"
  [--directory <path>]   # defaults to $PWD
  [--sender <name>]

unguibus send-user-message "<text>"
  [--directory <path>]   # defaults to $PWD
  [--sender <name>]

unguibus list-tasks [<queueName>]
  [--directory <path>]   # defaults to $PWD
  [--json]

unguibus cancel-task <id>
  [--directory <path>]   # defaults to $PWD

unguibus pending
  [--directory <path>]   # defaults to $PWD
  [--json]

unguibus register [<directory>]   # defaults to $PWD; idempotent

unguibus install    # idempotent; respects $UNGUIBUS_HOME
unguibus uninstall  # respects $UNGUIBUS_HOME
```

`--directory` defaults to `$PWD` when omitted on all commands that accept it.

`send-user-message` MUST be implemented as CLI-level sugar over `enqueue-task user_message "<text>"`. There MUST NOT be a separate REST route for it.

The CLI MUST NOT expose `claim` or `/hooks/*` — those are programmatic delivery paths, not human admin surface.

## install / uninstall

`unguibus install` MUST perform all 4 install actions defined in `specs/unguibus/deployment.md` and MUST be idempotent (re-running leaves existing entries in place, does not duplicate).

`unguibus uninstall` MUST reverse all 4 actions, removing only entries the install flow created.
