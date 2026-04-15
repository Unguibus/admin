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
- **Session ID**: UUID-looking string; uniqueness is per project directory, not global.

**Sidle is scoped to the session, not the workspace.** The project directory also contains workspace-level artifacts — most notably `memory/`, the per-project auto-memory. Memory is keyed to the workspace (cwd), not the session: it belongs to whatever project lives at that cwd. Moving a session to a different workspace means the session now participates in the destination workspace's memory — which is the right semantics for workspace-scoped context. sidle does not touch `memory/` or any other workspace-level state.

---

## Commands

- **`sidle move <session> <dest-dir>`** — relocate a session's transcript from its current project directory to `<dest-dir>`.
- **`sidle fork <session> <dest-dir>`** — copy the transcript to `<dest-dir>`, leaving the original in place. The fork gets a new session ID.
- **`sidle list [dir]`** — list sessions for the given dir (defaults to cwd). With `--all`, list every session across every project dir.
- **`sidle resume <session>`** — print the `cd` + `claude --resume` command to run a session from its actual location.
- **`sidle rm <session>`** — delete a session's transcript. Irreversible.
- **`sidle where <session>`** — print the source-cwd a session is registered under.
- **`sidle cat <session>`** — print the session's transcript. Supports `--follow` for live tailing.
- **`sidle poke <session> [-m <message>]`** — non-interactively resume a session with a prompt. Fire-and-forget by default.

Normative command requirements (flags, exit codes, failure modes) live in [`specs/sidle/cli.md`](../../specs/sidle/cli.md).

---

## Key design decisions

### Session resolution

Sessions resolve by exact UUID, unique prefix, or the aliases `latest` (most recently modified across all project dirs) and `here:latest` (scoped to the cwd). Prefix matching is a UX convenience — users don't remember full UUIDs.

### Fork session-ID policy

A fork always gets a new UUIDv4 session ID. This matches Claude Code's own fork convention — when a session is forked natively, the fork gets its own session ID and the original stays unchanged, producing two independent sessions. sidle follows the same model.

### Liveness safety

Moving or deleting a transcript while `claude` is actively appending to it risks data loss and corruption. sidle uses a best-effort heuristic (process scan + mtime freshness) to detect live sessions before destructive operations. The check is explicitly not a lock — a well-documented race is acceptable because the consequence is a truncated copy, not silent data loss. `--force` bypasses for operators who know better.

### Transcript path handling

sidle does not rewrite transcript contents after a move or fork. Transcripts are append-only records of what actually happened; rewriting paths would be revisionism and there's no principled mapping from source to destination paths. Claude's behavior on resume is unaffected by past paths — past tool results are replayed from the transcript, not re-executed; future tool calls reference the new cwd naturally. A one-line warning on `move`/`fork` surfaces the discrepancy without hiding it.

### Cross-platform

Windows is explicitly unsupported in v1. Claude Code's Windows encoded-cwd convention is undocumented and reportedly buggy (see [claude-code#19972](https://github.com/anthropics/claude-code/issues/19972), [#14403](https://github.com/anthropics/claude-code/issues/14403)). Shipping sidle on Windows would require guessing at the convention — wrong guesses corrupt on-disk state. Revisit once upstream encoding is documented and stable.

---

## Deployment / install

sidle ships as a Bun single-file executable via `bun build --compile`. No runtime Bun dependency for end users.

Install:
- **npm**: `npm install -g sidle` (unscoped; name confirmed available on npm)
- **bun**: `bun install -g sidle`
- **GitHub releases**: prebuilt binaries for Linux x86_64/arm64 and macOS x86_64/arm64. Signed with sigstore (TBD).

No service unit, no background process, no config file. sidle is a stateless CLI — every invocation computes everything from the filesystem.

sidle does not modify `~/.claude/settings.json`, hooks, or any other Claude Code configuration. It only touches `~/.claude/projects/<encoded-cwd>/`.

---

## Future / explicitly out of scope for v1

- **`sidle gc`** — prune empty project directories under `~/.claude/projects/`. Low priority; manual `rmdir` works.
- **`sidle rewrite <from>=<to>`** — post-hoc path rewriting in transcripts. Only if a real use case emerges.
- **`sidle diff <session-a> <session-b>`** — compare two transcripts. Useful for reconciliation but out of scope.
- **`sidle merge`** — reconcile two forks. Transcripts are append-only; merging them coherently is unsolved.
- **Watch mode** — real-time `list`. Use `watch -n 1 sidle list`.
- **Integration with unguibus** — sidle knows nothing about unguibus. Pairs well (especially `sidle cat --follow` for sessions spawned with stdio to `/dev/null`), but stays unaware by design.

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
