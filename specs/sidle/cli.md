# sidle CLI

**Status:** Draft  
**Applies to:** sidle v0.1+  
**Supersedes:** —

---

The key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY in this document are to be interpreted as described in RFC 2119 and RFC 8174.

---

## Overview

sidle is a stateless CLI. Every invocation discovers session state from the filesystem under `~/.claude/projects/` (or a configured override). sidle MUST NOT maintain its own state database or config file.

---

## Storage discovery

sidle MUST resolve the Claude Code projects directory in this order:

1. `--projects-dir <path>` CLI flag, if present.
2. `CLAUDE_PROJECTS_DIR` environment variable, if set.
3. Platform default: `~/.claude/projects/` on Linux and macOS.

If the resolved path does not exist, sidle MUST exit 1 with a human-readable message identifying the missing path. sidle MUST NOT auto-create the projects directory.

The encoded-cwd naming convention is the absolute path with every `/` replaced by `-`. sidle MUST reproduce this encoding exactly and MUST NOT attempt to detect or adapt to alternative schemes.

---

## Session resolution

Session arguments MUST be resolved in this order:

1. **Exact match.** If the argument is a UUID-shaped string and a transcript file with that name exists under any project dir, it resolves.
2. **Unique prefix match.** A prefix that matches exactly one transcript across all project dirs is accepted. An ambiguous prefix MUST cause sidle to exit 2 and print all matches.
3. **Alias `latest`.** Resolves to the session with the most recent mtime across all project dirs.
4. **Alias `here:latest`.** Like `latest` but scoped to the cwd's encoded project dir.

If no session matches, sidle MUST exit 1.

Leading and trailing whitespace in session arguments MUST be stripped. Prefix matching is case-sensitive (UUIDs are lowercase; sidle MUST NOT perform case-insensitive matching).

---

## Directory arguments

Commands that accept a `<dest-dir>` or `[dir]` argument MUST accept either:

- An absolute or relative filesystem path (resolved to absolute, then encoded).
- A pre-encoded project-dir name beginning with `-` (e.g. `-home-alice-code-foo`).

---

## Exit codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | Operation failure (session not found, liveness block, filesystem error, collision without `--force`, missing cwd) |
| `2` | Usage error (bad flag, ambiguous prefix, missing required argument, non-TTY rm without `--yes`) |

---

## Global flags

| Flag | Description |
|------|-------------|
| `--projects-dir <path>` | Override the Claude Code projects directory |
| `--quiet` | Suppress human-readable one-line success messages; errors still print |
| `--verbose` | Log each filesystem operation as it executes |
| `--json` | Machine-readable output (applies to any listing command) |
| `--no-color` | Disable ANSI color output |

sidle MUST honor the `NO_COLOR` environment variable per the no-color.org convention. Color output MUST be automatically disabled when stdout is not a TTY.

---

## Liveness check

Before any destructive operation (`move`, `fork`, `rm`), sidle MUST perform a liveness check using two signals:

1. **Process scan.** Enumerate running processes and check whether any has `--resume <session-id>` in its command line.
2. **Mtime freshness.** If the transcript's mtime is within the last 60 seconds, treat the session as potentially live even if no matching process was found.

If either signal fires, sidle MUST abort with exit 1, printing the offending pid (if known from the process scan) or the age of the last write (if detected by mtime alone).

`--force` MUST bypass both signals.

---

## Command: `move`

```
sidle move <session> <dest-dir> [--force] [--yes]
```

sidle MUST:

1. Resolve the session to `<source-project-dir>/<session-id>.jsonl`.
2. Run a liveness check. Exit 1 if live (unless `--force`).
3. Resolve `<dest-dir>` to `<dest-project-dir>`. Create it with `0700` permissions if it does not exist (matching Claude Code's own permissions).
4. If `<dest-project-dir>/<session-id>.jsonl` already exists, exit 1 and print the existing path (unless `--force`, which overwrites).
5. Move the transcript: use `rename(2)` if source and destination are on the same filesystem; fall back to copy-then-delete-source for cross-filesystem moves, writing to a temp name first and `rename(2)`'ing into place so no partial file is ever visible.
6. Leave `<source-project-dir>` on disk even if empty.
7. Leave workspace-level state (`memory/`, etc.) at both source and destination untouched.

On success, sidle MUST print: `Moved <session-id> from <decoded-src> to <decoded-dst>` (suppressed by `--quiet` or `--json`).

When the source and destination cwds differ, sidle MUST print a one-line warning that in-transcript path references still point at the source cwd.

---

## Command: `fork`

```
sidle fork <session> <dest-dir> [--force] [--yes]
```

Same flow as `move` with these differences:

- The source transcript MUST be left in place.
- The transcript is copied, not moved.
- The fork MUST receive a new UUIDv4 session ID.
- The new session ID MUST be printed on success so the caller can `claude --resume` it.

Liveness check applies: copying a live transcript may produce a truncated fork. `--force` bypasses.

The path-reference warning from `move` applies equally to `fork`.

---

## Command: `list`

```
sidle list [dir] [--all] [--sort=mtime|size|turns|id] [--limit <n>] [--full] [--iso] [--exact] [--json]
```

MUST be read-only. MUST NOT perform a liveness check.

Default human-readable columns:

| Column | Default | Flag to change |
|--------|---------|----------------|
| Session ID | First 8 chars | `--full` for the complete UUID |
| Modified time | Relative (e.g. "3h ago") | `--iso` for ISO 8601 |
| Transcript size | Human-readable (e.g. "5.6M") | — |
| Turn count | Line count of JSONL (approximation) | `--exact` for true count |
| First-user-prompt | First 60 chars of first user message | — |

`--all` MUST list sessions across all project dirs and MUST add a decoded-cwd column.

Default sort: `mtime` descending. Default `--limit`: 50.

`--json` MUST emit a JSON array of objects.

---

## Command: `where`

```
sidle where <session>
```

Prints the decoded cwd the session is registered under. MUST be read-only; no liveness check.

---

## Command: `resume`

```
sidle resume <session> [--exec] [--print-cwd]
```

Default behavior MUST print a shell-evaluable line:

```
cd /path/to/cwd && claude --resume <session-id>
```

`--exec` MUST run the command directly via exec, replacing the sidle process.

`--print-cwd` MUST print only the decoded cwd and nothing else.

If the source cwd does not exist on disk, sidle SHOULD print a warning but MUST still print the command (so the user can act on it).

---

## Command: `rm`

```
sidle rm <session> [--yes] [--force]
```

MUST require `--yes` OR interactive confirmation when stdin is a TTY (prompting `Delete session <id> from <decoded-cwd>? [y/N]`).

MUST exit 2 when stdin is not a TTY and `--yes` is absent.

Liveness check applies. `--force` bypasses.

MUST remove only the session transcript. MUST leave workspace-level state (`memory/`, etc.) and the project directory itself in place.

---

## Command: `cat`

```
sidle cat <session> [--pretty] [--turn <n>] [--last <n>] [--follow|-f] [--follow=all]
```

MUST be read-only. MUST NOT perform a liveness check. MUST NOT require `--force`.

**Default (raw JSONL).** Print the transcript file byte-for-byte to stdout.

**`--pretty`.** Render a human-readable view: user turns, assistant turns, tool calls with their inputs, tool results, and timestamps. Exact rendering format is implementation detail; the output MUST be readable in a terminal.

**`--turn <n>`.** Print the single turn at position `n` (1-indexed) instead of the full transcript.

**`--last <n>`.** Print only the last `n` turns.

**`--follow` / `-f`.** Print existing content, then stream new JSONL lines as Claude appends them. MUST exit on SIGINT. MUST exit 1 if the file does not exist at invocation time — MUST NOT wait for it to appear. `--follow=all` starts from the beginning of the file; default `--follow` starts from the current end.

---

## Command: `poke`

```
sidle poke <session> [-m <message>] [--wait] [--output] [--force]
```

Spawns `claude --resume <session-id> -p "<message>"` from the session's registered decoded cwd.

Default message when `-m` is omitted: `continue`.

**Fire-and-forget (default).** sidle MUST spawn `claude` detached (own process group, stdio to `/dev/null`), print the spawned pid, and exit `0` immediately.

**`--wait`.** sidle MUST remain attached and exit with the `claude` process's exit code.

**`--output`.** Pipe `claude`'s stdout/stderr to sidle's stdout/stderr. MUST imply `--wait`.

Liveness check applies. `--force` bypasses.

If the session's registered cwd does not exist on disk, sidle MUST exit 1.

If `claude` is not found on `PATH`, sidle MUST exit 1 with the message `"claude not found"`.

sidle MUST NOT write to the transcript directly. sidle MUST NOT inspect or parse `claude` output to determine success. sidle MUST NOT retry automatically.
