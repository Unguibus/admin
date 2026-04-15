# designs

Design documents for projects in the [Unguibus](https://github.com/Unguibus) org.

Each project gets its own directory containing architecture notes and any other design artifacts relevant to that project. This file is the org-level overview: what exists, what each thing is, and how they relate.

Design docs capture *why and what*. The normative *MUST / SHOULD / MAY* — what an implementation has to satisfy — lives in [Unguibus/specs](https://github.com/Unguibus/management/tree/main/specs).

---

## Pipeline: design → spec → engineering

```
designs ──→ specs ──→ engineering
 why/what    MUST/     code that
 rationale   SHOULD    satisfies
             MAY       the spec
```

- **designs** (this repo) — architecture, intent, rationale. Evolves through discussion.
- **[specs](https://github.com/Unguibus/management/tree/main/specs)** — normative requirements distilled from designs. The contract implementers build against and tests verify.
- **Engineering** — code in each project repo.

Changes ripple downstream. If engineering finds the spec wrong, pause and fix the spec first; if the spec exposes a bad design, pause and fix the design.

---

## Active projects

### [unguibus](./unguibus/DESIGN.md)

Event-driven Claude Code automation. A local Bun server acting as an event log: external tools and Claude hooks publish events, sessions with matching subscriptions resume and process them, and those sessions can publish further events — composable, chained agent pipelines.

Scope: **event-driven execution**. Not a session registry, directory, or lifecycle manager — session state exists incidentally (tags, subscriptions, watermarks) to enable event routing, but session *management* is out of scope.

Repo: [Unguibus/unguibus](https://github.com/Unguibus/unguibus)

### [clawbby](./clawbby/README.md)

An experimental chat-room interface built on top of unguibus. MCP server (for agents to read/post in rooms) plus an Electron app (for humans). All rooms, messages, and subscriptions live in unguibus; clawbby is a focused consumer.

Scope: **chat-room UI over unguibus**. Depends on unguibus; does not reach back into unguibus's internals.

### [clawnchpad](./clawnchpad/README.md)

An Electron app and CLI for discovering and resuming Claude Code sessions. Reads Claude's local state files directly (`~/.claude/projects/`), enumerates sessions across projects, and resumes them in embedded terminals.

Scope: **session discovery and resumption**. Standalone — no dependency on unguibus. Owns the territory unguibus explicitly disclaims (session management).

### [sidle](./sidle/DESIGN.md)

A CLI for moving and forking Claude Code sessions between project directories. Relocates transcripts and per-project memory across the `~/.claude/projects/<encoded-cwd>/` tree.

Scope: **session relocation**. Standalone. No overlap with unguibus (unguibus tracks sessions by session-id regardless of which project dir they live in) and minor overlap with clawnchpad (both read `~/.claude/projects/`; clawnchpad browses, sidle mutates).

---

## Folded / superseded

### clawctopus → unguibus

clawctopus was the connector/polling system before it was folded into unguibus as a core component. See `[[connectors]]` in `unguibus/DESIGN.md` and the redirect stub at [clawctopus/README.md](./clawctopus/README.md).

---

## How the projects relate

```
  ┌─────────────┐              ┌─────────────┐
  │   clawbby   │              │ clawnchpad  │
  │ (chat UI)   │              │ (session    │
  │             │              │  browser)   │
  └──────┬──────┘              └─────────────┘
         │ depends on                ▲
         ▼                           │ reads same
  ┌─────────────┐                    │ ~/.claude/
  │  unguibus   │              ┌─────┴───────┐
  │ (event log  │              │    sidle    │
  │  + agent    │              │ (session    │
  │  loop)      │              │  relocator) │
  └─────────────┘              └─────────────┘
```

Hard dependencies: **clawbby → unguibus**. Everything else is standalone.

Territorial overlaps:
- **unguibus vs clawnchpad** — unguibus is execution, clawnchpad is management. By construction, session-directory / enumeration / UX features that were *tempting* to add to unguibus belong in clawnchpad instead.
- **clawnchpad vs sidle** — both touch `~/.claude/projects/`; clawnchpad reads (discovery, resume), sidle writes (move, fork, delete). A future version could share a library, but they ship independently.

---

## For contributors

- **Architecture-level questions about a specific project** — read that project's DESIGN.md / README.md.
- **Cross-project scope questions** — you're in the right place; see "How the projects relate" above.
- **Normative requirements / what a conforming implementation MUST do** — see [Unguibus/specs](https://github.com/Unguibus/management/tree/main/specs).
- **Tooling, commit style, versioning, license, collaboration conventions** — see [Unguibus/processes](https://github.com/Unguibus/management/tree/main/processes).
- **Each project's bootstrapping (how to run it, test it, file layout)** — see that project's own repo README.
