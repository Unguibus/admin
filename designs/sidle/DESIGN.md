# sidle

A small CLI for moving and forking Claude Code sessions between project directories.

---

## Purpose

Claude Code stores each interactive session as a `<session-id>.jsonl` file under `~/.claude/projects/<encoded-cwd>/`, where `<encoded-cwd>` is the working-directory absolute path with `/` replaced by `-`. Alongside the transcript, per-project auto-memory lives at `~/.claude/projects/<encoded-cwd>/memory/`.

Today there's no supported way to relocate a session to a different project directory: if you `mv` the source directory, or want to resume a session from a renamed/moved path, the session becomes unreachable because `claude --resume` resolves sessions relative to the current cwd's encoded path. Users end up manually moving `.jsonl` files under `~/.claude/projects/` and remembering to also move the `memory/` dir — or losing context.

sidle is the fix: a focused CLI that moves, forks, lists, and resumes sessions across project directories while keeping the filesystem-level conventions correct.

Non-goals:
- Editing transcript contents
- Merging or reconciling diverged sessions (e.g. two forks that both advanced)
- Managing or inspecting Claude Code's internal registries beyond what's visible on disk
- Anything that mutates the conversation — sidle only moves bytes around

---

## Session model

From sidle's perspective, a Claude Code "session" is exactly one file on disk:

- **Transcript**: `~/.claude/projects/<encoded-cwd>/<session-id>.jsonl` — append-only JSONL of turns, tool calls, and results. This is the entire session.
- **Session ID**: UUID-looking string; uniqueness is per project directory, not global. Two different project dirs may each hold a `<same-session-id>.jsonl`.

**Sidle is scoped to the session, not the workspace.** The project directory (`~/.claude/projects/<encoded-cwd>/`) also contains workspace-level artifacts — most notably `memory/`, the per-project auto-memory. Memory is keyed to the workspace (cwd), not the session: it belongs to whatever project lives at that cwd, and any session resumed in that cwd reads it. Moving a session to a different workspace means the session now participates in the destination workspace's memory (if any) and no longer sees the source workspace's memory — which is exactly the right semantics for workspace-scoped context. sidle does not move, copy, merge, or inspect `memory/` or any other workspace-level state.

Nothing else in `~/.claude/projects/<encoded-cwd>/` is touched by sidle — any other files in that dir are left untouched, and the dir itself is left in place after a `move` (in case other sessions still live there).

---

## Commands

Catalog of the top-level commands. Each is detailed in a later section.

- **`sidle move <session> <dest-dir>`** — relocate a session's transcript (and memory, if present) from its current project directory to `<dest-dir>`'s encoded project directory.
- **`sidle fork <session> <dest-dir>`** — copy the transcript (and memory, if present) to `<dest-dir>`'s encoded project directory, leaving the original in place. The fork gets a new session ID, matching Claude Code's own fork convention.
- **`sidle list [dir]`** — list sessions for the given dir (defaults to cwd). With `--all`, list every session across every project dir under `~/.claude/projects/`.
- **`sidle resume <session>`** — print the `cd` + `claude --resume` command to run the session from its actual location; with `--exec`, run it directly. Useful when you don't remember which dir a session lives under.
- **`sidle rm <session>`** — delete a session's transcript and its memory dir if one exists. Irreversible; requires `--yes` or interactive confirmation.
- **`sidle where <session>`** — print the source-cwd that a session is registered under (the decoded form of `<encoded-cwd>`).
- **`sidle cat <session>`** — print the session's transcript (the raw JSONL, or a human-readable render) to stdout. Supports `--follow` for live tailing.
- **`sidle poke <session> [-m <message>]`** — non-interactively resume a session with a prompt (`claude --resume <id> -p "<message>"` from the session's registered cwd). Fire-and-forget by default.

All commands accept `--json` for machine-readable output. Exit codes: `0` success, `1` operation failure (session not found, liveness block, filesystem error), `2` usage error.

---

## Session resolution

Session arguments are resolved in this order:

1. **Exact session-id match.** If the argument is a valid UUID-shaped string and a transcript file with that name exists under any project dir, it's resolved.
2. **Unique prefix match.** A prefix long enough to match exactly one transcript across all project dirs is accepted (e.g. `a21f` is fine if no other session shares that prefix). Ambiguous prefixes error with the list of matches.
3. **Alias `latest`.** The literal string `latest` resolves to the session with the most recent `mtime` across all project dirs. Useful for quick forks of whatever you just worked in: `sidle fork latest ./scratch`.
4. **Alias `here:latest`.** Like `latest` but scoped to the cwd's project dir.

Commands that take a dir argument (`<dest-dir>` for `move`/`fork`, `[dir]` for `list`) accept either:
- An absolute or relative path, resolved to an absolute path and then encoded (this is the common case).
- A pre-encoded project-dir name starting with `-` (e.g. `-home-alice-code-foo`) — for the rare case where the target cwd no longer exists on disk but you want to move a session there anyway.

---

## Operation: `move`

`sidle move <session> <dest-dir>` performs an atomic-ish relocation:

1. **Resolve** the session to `<source-project-dir>/<session-id>.jsonl`.
2. **Liveness check** (see "Liveness safety" below). If the session appears to be actively in use by a running `claude` process, abort with a clear error. `--force` bypasses the check.
3. **Resolve destination** to `<dest-project-dir>` = `~/.claude/projects/<encoded-dest-dir>/`. Create it if it doesn't exist (with `0700` perms to match Claude's own permissions).
4. **Collision check.** If `<dest-project-dir>/<session-id>.jsonl` already exists, abort (the destination already has a session with the same ID — likely a prior fork that was never reconciled). `--force` overwrites.
5. **Move the transcript** with `rename(2)` if source and destination are on the same filesystem (atomic). If cross-filesystem, fall back to copy-then-delete-source, with the copy written to a temp name and `rename(2)`'d into place so a reader never sees a partial file.
6. **Leave `<source-project-dir>` on disk** even if it's now empty — other tooling may have opinions about the dir's existence, and empty-dir cleanup is a separate concern (`sidle gc`, see Future). Workspace state at the source (`memory/` etc.) is not touched.

Output: `Moved <session-id> from <decoded-src> to <decoded-dst>` (one line, omitted under `--json`).

Failure modes:
- Source not found → exit 1
- Destination collision without `--force` → exit 1, print existing path
- Liveness block → exit 1, print pid
- Filesystem error → exit 1, print OS error

---

## Operation: `fork`

`sidle fork <session> <dest-dir>` is a copy, not a move. Same flow as `move` except:

- The source transcript is left in place.
- The transcript is copied (not renamed) into the destination under its new session ID.
- Liveness check still applies: a live session's transcript is still being written, so copying it mid-turn could produce a truncated copy. `--force` bypasses.

**Fork session-ID policy.** The fork always gets a new UUIDv4 session ID. This matches [Claude Code's own fork convention](https://code.claude.com/docs/en/agent-sdk/sessions.md#fork-to-explore-alternatives) — when a session is forked natively (Agent SDK `fork_session` option, or editing/rewinding a message in the CLI), the fork gets its own session ID and the original's ID and history stay unchanged, producing two independent sessions.

sidle's fork follows the same model: the copy at `<dst>/<new-uuid>.jsonl` is byte-identical to the source's transcript content at fork time but registered under a new ID. The new session ID is printed on success so the user can `claude --resume <new-uuid>` it.

Any in-transcript references to absolute paths (tool calls, file reads) still point at the source cwd; see "Transcript path handling" below.

---

## Operation: `list`

`sidle list [dir]` — prints sessions for the given directory (cwd if omitted).

Columns (human-readable default):
- Session ID (first 8 chars, full with `--full`)
- Modified time (relative, e.g. "3h ago"; absolute ISO 8601 with `--iso`)
- Size of transcript (human, e.g. "5.6M")
- Number of turns (cheap approximation: line count of JSONL; exact with `--exact`)
- First-user-prompt preview (first 60 chars of the first user message, for at-a-glance "what was this about")

Flags:
- `--all` — list every session across every `~/.claude/projects/` subdir; adds a column for the decoded cwd.
- `--sort=mtime|size|turns|id` — sort key; default `mtime` desc.
- `--limit <n>` — cap output; default 50.
- `--json` — machine-readable; emits an array of objects.

`sidle list` is read-only and runs no liveness check.

---

## Operation: `resume`

`sidle resume <session>` — the "I don't remember which dir this session lives in" command.

Default behavior prints a shell-evaluable line:

```
cd /home/alice/code/foo && claude --resume a21ff8be-4b70-499c-ba35-65e0159e76f0
```

This is meant to be consumed via `eval "$(sidle resume latest)"` or just read and pasted. Two explicit flags:

- `--exec` — sidle runs the command itself (`execve` into a shell that runs the above). Bypasses the "print + eval" dance but means sidle is now in the call chain of your session.
- `--print-cwd` — print only the decoded cwd (no `cd` prefix, no `claude --resume`). For use in other tooling.

Resume does not verify that the source cwd still exists on disk — if it doesn't, `claude --resume` will fail with Claude's own error. sidle surfaces a warning but still prints the command so the user can decide to recreate the dir or use `sidle move` to relocate the session to an extant path.

---

## Operation: `rm`

`sidle rm <session>` — delete a session's transcript.

- Requires `--yes` OR interactive confirmation (the command prompts `Delete session X from <decoded-cwd>? [y/N]` when stdin is a TTY; errors when non-TTY and `--yes` absent).
- Liveness check applies — running sessions can't be deleted without `--force`.
- Only the transcript is removed. Workspace state (`memory/` etc.) at that project dir is untouched.
- The project directory itself is left in place even if empty (same rationale as `move`).

Irreversible — sidle does not keep a trash / undo buffer. If that matters, `sidle fork <session> <safe-dir>` before `rm`.

---

## Operation: `cat`

`sidle cat <session>` — read and print the session's transcript.

**Why this exists.** Claude Code transcripts are stored at `~/.claude/projects/<encoded-cwd>/<session-id>.jsonl`, but locating the file requires knowing both the session id and its encoded-cwd. `sidle cat` collapses "find the file + print it" into one step using sidle's existing session resolution (exact, prefix, `latest`, `here:latest`). It is the read counterpart to `sidle rm` / `sidle where`: inspect-before-act or inspect-only-to-look.

A concrete motivating case: orchestrators like unguibus spawn `claude --resume <id> -p` with stdio wired to `/dev/null` — the spawner-visible stdout is discarded, but Claude still writes its full session history to its own JSONL. Without `sidle cat`, a user who wants to see what the spawned session did has to hand-construct the encoded-cwd path. With `sidle cat`, it's `sidle cat <id>` or `sidle cat latest`.

**Modes.**

- **Raw JSONL (default).** Prints the transcript file byte-for-byte to stdout. Preserves the on-disk format so downstream tools (`jq`, grep, custom analyzers) can consume it.
- **`--pretty`.** Render a human-readable view: user turns, assistant turns, tool calls with their inputs, tool results, and timestamps — each as a bounded-width block. Exact rendering is implementation detail; the contract is "readable in a terminal, not a full re-implementation of the Claude Code UI."
- **`--turn <n>`.** Print a single turn (1-indexed) instead of the full transcript. Pairs with `--pretty` for focused inspection; pairs with raw mode for `jq`-style slicing.
- **`--last <n>`.** Print only the last N turns. Default `--pretty`'s most common use case.

**`--follow` / `-f`.** Tail mode. Prints existing content, then streams new lines as Claude appends them. Exit on SIGINT. Useful for watching an agent-loop-spawned session in real time (again: unguibus case). Implementation: `tail -f`-shaped — open the file, seek to end (or start, with `--follow=all`), read until EOF, then watch for appends via `fs.watchFile` or equivalent. No liveness check; tailing a file is nondestructive.

**Failure modes.**
- Session not found → exit 1 (same as other read commands).
- File unreadable (permissions, corruption) → exit 1 with the OS error.
- `--follow` on a non-existent file → exit 1, does not wait for the file to appear.

`sidle cat` is read-only; no liveness block, no `--force`, no mutation. The one interaction with liveness: when tailing a live session with `--follow`, the user sees turns appear as they're written — that is the feature, not a hazard.

---

## Operation: `poke`

`sidle poke <session> [-m <message>]` — re-spawn a session non-interactively with a small prompt. Implementation shape:

```
cd <decoded-cwd> && claude --resume <session-id> -p "<message>"
```

**Why this exists.** `sidle resume --exec` already handles interactive resume. `poke` is the non-interactive sibling: the use case is nudging a session that was spawned by an orchestrator (unguibus, a script, a cron job) and exited stuck — a permission prompt went unanswered, a rate limit fired mid-turn, a tool-call timed out, the network briefly dropped. The session's transcript is intact; it just needs another turn to push it forward. Opening an interactive terminal for a one-line "continue please" is overkill; `sidle poke` is that one-liner.

A companion observation, not a dependency: sessions spawned with stdio wired to `/dev/null` (unguibus's pattern) benefit from `sidle cat --follow` to observe — but `cat` alone can't *drive* a stuck session forward. `poke` closes that gap.

**Default message.** If `-m` is omitted, sidle uses a conventional default: `continue` (single token). Rationale: the most common poke is "just take another swing." Users with a specific nudge supply `-m "<text>"`.

**Spawn modes.**

- **Fire-and-forget (default).** sidle spawns `claude` detached (its own session / process group, stdio to `/dev/null`), prints the spawned pid, and exits `0` immediately. The session runs to completion on its own. This is the shape that fits cron / scripting.
- **`--wait`.** sidle stays attached and exits with the `claude` process's exit code. Stdio is still `/dev/null` unless `--output` is set.
- **`--output`.** Pipe `claude`'s stdout/stderr to sidle's. Implies `--wait`. Useful for interactive operator "I want to see what happened" runs.

**Cwd handling.** Same as `resume` — sidle `cd`s into the session's registered decoded cwd before spawning. If that cwd no longer exists, exit `1` with the same warning `resume` emits. Claude's session-resolution depends on cwd, so there's no workaround.

**Liveness interaction.** If the session is already live (per the Liveness safety check), `poke` exits `1` with the offending pid — pushing a second `claude --resume` at the same session-id while the first is still running would trigger session takeover in unguibus or a confusing interleave in a non-unguibus setup. `--force` bypasses, same semantics as other commands.

**Failure modes.**
- Session not found → exit `1`.
- Liveness block → exit `1` with pid; `--force` overrides.
- Source cwd missing → exit `1` with decoded path.
- `claude` binary not on PATH → exit `1` with "claude not found".
- Under `--wait`: sidle exits with `claude`'s exit code; `--output` forwards whatever `claude` wrote.

**What `poke` explicitly does NOT do.**
- Does not write to the transcript directly — that's Claude's job. sidle only spawns the process.
- Does not inspect or parse `claude` output to decide whether the poke "worked."
- Does not retry on its own. A poked session that exits stuck again needs another `poke` (or a human to look at it).
- Does not integrate with unguibus (no event publishing, no watermark advance). If unguibus is watching the session, its hooks will fire normally on the new turns — but that's a side effect of Claude running, not something sidle arranges.

Scope note: `poke` spawns `claude`, which is the only primitive in sidle that does. This keeps sidle stateless w.r.t. its own storage (no queue, no retry state) — the "state" is entirely in Claude's session files. If a future feature needs sidle-managed state (scheduled pokes, retry budgets), that's a separate design call; v1 `poke` is a one-shot spawn.

---

## Liveness safety

Moving or deleting a transcript while a `claude` process is actively appending to it risks:
- Data loss (bytes written after the last sync are in the source; the copy doesn't see them)
- Corruption (partial JSON lines if the reader copies mid-write)
- Confusing `claude --resume` behavior if the transcript disappears mid-turn

sidle's liveness heuristic combines two cheap signals:

1. **Command-line scan.** Enumerate running processes (`ps` on macOS/Linux, `tasklist` on Windows) and look for a process whose command line contains `--resume <session-id>`. No FD scan — it's OS-specific, requires elevated permissions on some setups, and doesn't meaningfully improve accuracy for this use case.
2. **Mtime freshness.** `stat` the transcript. If its mtime is within the last 60 seconds, treat as potentially live even if no matching process was found.

If either signal fires, the session is considered live and destructive operations (move, fork, rm) abort with a clear error (offending pid if known, age of last write otherwise). `--force` bypasses both checks.

The check is best-effort, not a lock. False negatives are possible (race between check and operation, unusual process invocation patterns). This is acceptable because the consequence of a rare race is a truncated copy, not silent data loss — the source transcript is never deleted until after a successful copy (for cross-filesystem moves) or until after the `rename(2)` succeeds (same filesystem).

Fork is subject to the same check because copying a file being appended to can produce a truncated copy at the destination — the source remains intact but the fork is damaged.

---

## Transcript path handling

Claude Code transcripts contain tool-call records with absolute file paths from the original cwd. After `sidle move` or `sidle fork` to a different cwd, those paths still reference the **source** cwd, not the destination.

sidle's policy: **do not rewrite transcript contents.** Rationale:

- The transcript is an append-only record of what actually happened, including which exact files were read. Rewriting paths would be revisionism and would break assumptions downstream tools make about transcript integrity.
- Path rewriting is under-specified: if the source was `/home/alice/code/foo/src/index.ts` and the destination is `/tmp/play`, what does "rewrite the path" even mean? There's no principled mapping.
- Claude Code's behavior when resuming: past tool results are replayed from the transcript, not re-executed. Paths in past tool calls are informational. Future tool calls reference the *new* cwd naturally because Claude reads them from its live environment.

Consequence the user must understand: a forked session "remembers" files from the source project. If the destination cwd has different files, Claude may hallucinate consistency with the transcript's paths. sidle prints a one-line warning after `move`/`fork` when the source and destination cwds differ, pointing at this section of the docs.

`--rewrite-paths <from>=<to>` is deliberately not implemented in v1. If demand materializes, it'd be a separate post-processing command (`sidle rewrite`), not baked into move/fork.

---

## CLI surface

Binary: `sidle`.

```
sidle move <session> <dest-dir> [--force] [--yes]
sidle fork <session> <dest-dir> [--force] [--yes]
sidle list [dir] [--all] [--sort=mtime|size|turns|id] [--limit <n>] [--full] [--iso] [--exact] [--json]
sidle resume <session> [--exec] [--print-cwd]
sidle rm <session> [--yes] [--force]
sidle where <session>
sidle cat <session> [--pretty] [--turn <n>] [--last <n>] [--follow|-f]
sidle poke <session> [-m <message>] [--wait] [--output] [--force]
sidle --version
sidle --help
```

**Human output is the default**; `--json` switches any listing command to a JSON array.

**Colors.** Auto-detect TTY; `--no-color` force-disables. `NO_COLOR` env var is honored per `no-color.org` convention.

**Session argument normalization.** Leading/trailing whitespace is stripped. Case-insensitive prefix matching is not done (UUIDs are lowercase; we don't guess).

**Exit codes.** `0` success; `1` operation failure (session not found, liveness block, filesystem error, collision without force); `2` usage error (bad flag, ambiguous prefix, missing required argument).

**Global flags.**
- `--projects-dir <path>` — override `~/.claude/projects/` (for testing, dev, or non-default Claude installs).
- `--quiet` — suppress human-readable one-line success messages (errors still print).
- `--verbose` — log each filesystem operation as it happens.

---

## Storage discovery

sidle finds `~/.claude/projects/` in this order:

1. `--projects-dir <path>` flag if present.
2. `CLAUDE_PROJECTS_DIR` env var if set.
3. Platform default:
   - **Linux / macOS**: `~/.claude/projects/`

If the resolved path doesn't exist, sidle exits `1` with a message: "no Claude Code projects directory found at <path>". It does not auto-create `~/.claude/projects/` — creation of that tree is Claude Code's responsibility.

The encoded-cwd naming convention is assumed to be `absolute-path-with-/-replaced-by--`. sidle reproduces this exactly; it does not attempt to detect or adapt to alternative schemes. If Claude Code changes its on-disk layout, sidle will need a corresponding update and a version bump.

---

## Cross-platform

sidle is a Bun + TypeScript binary for consistency with the other unguibus-org tooling.

- **Linux / macOS**: supported in v1. `rename(2)` for same-fs moves; `ps` for liveness.
- **Windows**: **not supported in v1.** Claude Code's Windows encoded-cwd convention is undocumented and reportedly buggy (see [claude-code#19972](https://github.com/anthropics/claude-code/issues/19972), [#14403](https://github.com/anthropics/claude-code/issues/14403)). Shipping sidle on Windows would require either guessing at the convention (risk of corrupting on-disk state if the guess is wrong) or building a runtime-detection layer (non-trivial, and still blocked by the upstream bugs). On Windows, sidle exits with a clear "Windows not supported in this release" message. Revisit once the upstream encoding is documented and stable.

---

## Deployment / install

sidle ships as a Bun single-file executable via `bun build --compile`. No runtime Bun dependency for end users.

Install:
- **npm**: `npm install -g sidle` (unscoped; name confirmed available on npm).
- **bun**: `bun install -g sidle`.
- **GitHub releases**: prebuilt binaries for Linux x86_64/arm64 and macOS x86_64/arm64. Signed with sigstore (TBD).

No service unit, no background process, no config file. sidle is a stateless CLI — every invocation computes everything from the filesystem.

`sidle` does not modify `~/.claude/settings.json`, hooks, or any other Claude Code configuration. It only touches `~/.claude/projects/<encoded-cwd>/`.

---

## Future / explicitly out of scope for v1

- **`sidle gc`** — prune empty project directories under `~/.claude/projects/`. Low priority; manual `rmdir` works.
- **`sidle rewrite <from>=<to>`** — post-hoc path rewriting in transcripts. Only if a real use case emerges.
- **`sidle diff <session-a> <session-b>`** — compare two transcripts (e.g. a fork vs the evolved source). Useful for reconciliation but out of scope for a move-things-around tool.
- **`sidle merge`** — reconcile two forks. Not happening; transcripts are append-only, merging them coherently is an unsolved problem.
- **Watch mode** — real-time `list` that updates as sessions are written. Use `watch -n 1 sidle list` if you need this.
- **Integration with unguibus** — sidle knows nothing about unguibus; unguibus tracks sessions by session-id independent of which project dir they live in. If a user moves a session with sidle, unguibus continues to find it via hooks firing with the same session-id. `sidle cat` is a convenience read path that happens to pair well with unguibus-spawned sessions (whose stdio is `/dev/null`), but sidle remains unaware of unguibus — no API calls, no config knowledge, just file reads under `~/.claude/projects/`.

---

## Work Order

Implementation priority order. Each item is a self-contained slice that can be committed independently.

1. **`sidle cat --follow` — live transcript tailing** *(first priority)*
   Implement `sidle cat <session>` with `--follow` / `-f` tailing. This is the core MVP use case: watching an unguibus-spawned agent session in real time when its stdio is wired to `/dev/null`. Covers:
   - Session resolution (exact UUID, prefix, `latest`, `here:latest`)
   - Storage discovery (`~/.claude/projects/` default, `--projects-dir` override, `CLAUDE_PROJECTS_DIR` env)
   - Raw JSONL output (default), `--pretty` render, `--last <n>`, `--turn <n>`
   - `--follow` / `-f`: print existing content then tail for appends; exit on SIGINT
   - Exit codes: `0` success, `1` session not found / unreadable, `2` usage error
   - Bootstrap skeleton first (README, LICENSE, CHANGELOG, package.json at 0.0.0, biome.json, tsconfig.json, CI workflow), then implement in slices

2. **`sidle list` — session listing**
   `sidle list [dir]` with `--all`, `--sort`, `--limit`, `--json`. Read-only; no liveness check.

3. **`sidle where` — print session cwd**
   `sidle where <session>` — print the decoded cwd for a session.

4. **`sidle move` and `sidle fork` — session relocation**
   Move and fork with liveness check, collision detection, atomic rename.

5. **`sidle resume` and `sidle rm`**
   Resume (print or exec the `cd + claude --resume` command) and rm (with confirmation).

6. **`sidle poke` — non-interactive session nudge**
   Fire-and-forget `claude --resume <id> -p "<message>"` spawn.
