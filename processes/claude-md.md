# CLAUDE.md conventions

How we set up agent context (CLAUDE.md files and their imports) so an agent working in any repo automatically picks up the right designs, specs, and processes.

---

## Workspace layout

The `admin/` repo (this one) sits alongside each project repo under a shared parent directory:

```
<workspace>/
  admin/
    ideas/
    designs/
    specs/
    processes/
    CLAUDE.md
    README.md
  unguibus/
  clawbby/
  clawnchpad/
  sidle/
  .github/         (if present)
```

The parent directory name is the contributor's choice; `unguibus/` is common. What matters is that `admin/` sits next to the project repos — cross-repo `@../admin/...` imports in CLAUDE.md files resolve relative to the importing file, so the sibling layout is what makes them work.

Contributors who clone only one project repo will not get the `admin/` context. That's acceptable for a drive-by fix, but anyone doing sustained work on a project should check out `admin/` alongside the project repo.

---

## Per-location CLAUDE.md template

### `admin/CLAUDE.md`

The admin repo's own top-level CLAUDE.md imports the aggregator (resolving within the repo, not across repos):

```markdown
@./processes/ALL.md
```

### `admin/ideas/CLAUDE.md`, `admin/designs/CLAUDE.md`, `admin/specs/CLAUDE.md`

Each subdir in the admin repo has its own CLAUDE.md that imports the aggregator via a sibling relative path:

```markdown
@../processes/ALL.md
```

Agents working in any of these subdirs get the full process set. Specs derive from designs, but there's no single "designs overview" file worth auto-loading — `../designs/README.md` is an index, not an authoritative source, and the authoritative content lives in per-project DESIGN.md files. When working on a specific project's spec, agents should read `../designs/<project>/DESIGN.md` directly rather than relying on a blanket import.

### `admin/processes/` — no CLAUDE.md

This subdir *is* the processes. A CLAUDE.md here would be self-referential without benefit.

### Project repos (`unguibus/`, `clawbby/`, `clawnchpad/`, `sidle/`, …)

Every project repo's CLAUDE.md MUST `@`-import the aggregator from the admin sibling, and SHOULD `@`-import the project's own design and spec docs **when they are small enough to fit comfortably in every agent's default context**.

Template:

```markdown
@../admin/processes/ALL.md
@../admin/designs/<project>/DESIGN.md
@../admin/specs/<project>/README.md
```

Add `@../admin/specs/<project>/<spec-name>.md` lines per spec file as the specs subdir fills in. If the project has multiple design documents (e.g. `DESIGN.md`, `DECISIONS.md`), add an `@` line for each one the agent should have loaded by default.

**Size threshold: ~40k characters.** Above that, Claude Code warns that auto-loading the file degrades performance — every session pays the context cost even for tasks that don't touch the doc. When a design doc (or any `@`-imported file) crosses that line, **drop the `@`-import and reference the path by name in the body of CLAUDE.md instead**, with a note that the agent should read it directly on demand. The aggregator's own imports stay — they're small by design. The point of CLAUDE.md is orientation, not vendoring: an agent knowing *where* to read is enough; forcing a large doc into every session is not.

Project teams MAY add project-specific content to their CLAUDE.md *below* the imports (danger flags, test conventions, local build tips), but the imports are the load-bearing bit — they keep the project in sync with admin-level context without copying.

---

## Keeping imports current

Because downstream CLAUDE.md files import `admin/processes/ALL.md` (not individual files), new process docs propagate automatically — no per-repo CLAUDE.md update needed.

**Ownership:** A commit that adds a new file to `admin/processes/` MUST also add an `@./<new-file>.md` line to `admin/processes/ALL.md`. Forgetting this is a policy bug — the file exists in the repo but never reaches any agent.

**Check on entry:** When an agent starts a session in any repo that imports `ALL.md`, it SHOULD compare `ALL.md`'s import list against the actual `.md` files in `admin/processes/`. If the sets differ, flag it.

**Project-specific imports (design, spec):** Project repos import their own design and spec docs explicitly — those paths change per project, so no aggregator applies. When a project adds a new design or spec file, the project maintainer updates that project's CLAUDE.md.

**Don't copy content:** Never inline process / design / spec content into a project CLAUDE.md. Always import. Copies drift; imports don't.

---

## Why imports rather than symlinks or vendoring

- **Imports** — Claude Code resolves them at session start; single source of truth in `admin/processes/`; updates are immediate for anyone with `admin/` checked out as a sibling.
- **Symlinks** — don't survive `git clone` and behave poorly on Windows.
- **Vendoring** (copying process docs into each repo) — guarantees drift.

Imports are the only option that preserves single-source-of-truth and works cross-platform.

---

## Resolution rules (Claude Code @ imports)

- Paths resolve relative to the file containing the import, not the working directory.
- Maximum 5 hops of recursive imports.
- Both relative (`@../path`) and absolute (`@/abs/path`, `@~/home/path`) paths are supported.
- Sibling CLAUDE.md files are NOT auto-loaded — only the one at the working directory root plus explicit imports.
