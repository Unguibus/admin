# processes

Shared conventions and governance for projects in the [Unguibus](https://github.com/Unguibus) org.

This subdir of the [management repo](../README.md) answers "how we work" — tooling choices, commit style, versioning, licensing, collaboration norms, and repo conventions. Project-specific code, architecture, and bootstrapping live in each project's own repo; org-level design and scope boundaries live in the sibling [designs/](../designs/) subdir; normative requirements an implementation must satisfy live in the sibling [specs/](../specs/) subdir.

---

## Index

- **[tooling.md](./tooling.md)** — test framework, linter/formatter, runtime
- **[source-control.md](./source-control.md)** — commit convention, branching, versioning, changelog
- **[workflow.md](./workflow.md)** — ideas→design→spec→engineering pipeline, one-maintainer rule, scope boundaries, when to pause vs proceed
- **[repos.md](./repos.md)** — repo conventions: README, LICENSE, profile page, ownership
- **[claude-md.md](./claude-md.md)** — workspace layout and CLAUDE.md import conventions for agent context
- **[admin/](./admin/)** — ops and governance procedures for org-level repos (discipline differences, repo creation checklist, default branch policy)

---

## Scope of this repo

What lives here:

- Decisions that apply **across** org projects (tooling standards, commit style, license default).
- Norms for how designers and implementers collaborate (e.g. "pause on design contradictions, proceed + note on gaps").
- Policy about what each project-repo must contain (e.g. "every repo has a LICENSE file").

What does *not* live here:

- Project-specific code, architecture, or bootstrapping — lives in each project's repo.
- Architecture and scope boundaries — lives in [designs](https://github.com/Unguibus/management/tree/main/designs).
- Normative requirements (MUST / SHOULD / MAY) that implementations are tested against — lives in [specs](https://github.com/Unguibus/management/tree/main/specs).
- One-off ops actions (renaming a repo, creating a branch) — those are just done, not documented here.

If a doc is project-specific, it belongs in that project's repo. If it's architecture-level, it belongs in designs. If it's a normative requirement, it belongs in specs. If it's "how we work across everything," it belongs here.
