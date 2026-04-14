# Workflow

How work flows through an Unguibus-org project: the ideas → design → spec → engineering pipeline, scope boundaries, the one-maintainer-per-project rule, bootstrap discipline, and cross-project coordination.

---

## Pipeline: ideas → design → spec → engineering

Work flows downstream through four layers:

- **[ideas](https://github.com/Unguibus/admin/tree/main/ideas)** — pre-design parking lot. Non-normative, non-committal. Graduation into designs is a file move from `admin/ideas/` to `admin/designs/`, not a promotion within `ideas/`.
- **[designs](https://github.com/Unguibus/admin/tree/main/designs)** — why and what. Architecture, intent, rationale. Discursive.
- **[specs](https://github.com/Unguibus/admin/tree/main/specs)** — the contract. Normative MUST / SHOULD / MAY statements distilled from designs. Testable.
- **Engineering** — code in each project repo that satisfies the spec. Tests verify the spec.

When you hit a problem:

- **Engineering contradicts the spec** — pause. Either the spec is wrong (fix the spec first, then code) or the code is wrong (fix the code). Don't silently diverge.
- **Spec contradicts the design** — pause. Fix the design, then re-derive the spec.
- **Design has a gap the spec needs to resolve** — resolve it in the spec and update the design to match; don't let them drift.

Changes ripple *downstream* automatically (a design change may require a spec change, which may require engineering work). Changes never silently ripple *upstream* — if you find you need to change a layer above you, say so.

---

## Design strictness

Each project has a design doc (in [Unguibus/designs](https://github.com/Unguibus/admin/tree/main/designs)) that captures architecture and intent. These docs are **load-bearing** — they've been iterated on carefully and subsequent implementation decisions reference them.

**When you hit a genuine problem mid-implementation:**

- **Contradicts the design** — pause and surface it. Don't silently update DESIGN.md to match your implementation. Flag the conflict, discuss, then update the design doc with the new decision (and ideally a DECISIONS.md entry explaining what changed and why).
- **Fills a gap the design didn't address** — proceed. Leave a short code comment or PR note so the design can absorb the decision later if it becomes load-bearing. Don't block on design ratification for every judgment call.
- **Needs a new DACI entry** — if the decision is non-trivial and future-you (or a future maintainer) would want to understand the reasoning, add a DACI-style entry in the appropriate DECISIONS.md (see split below), copying the format from `designs/unguibus/DECISIONS.md`.

The heuristic: **if I got it wrong, would the design doc need to change?** If yes → pause. If no → proceed.

### Which DECISIONS.md?

- **Design-level decisions** (architecture, scope, intent, cross-project boundaries) → `designs/<project>/DECISIONS.md`.
- **Implementation-level decisions** (refinements discovered during coding, non-trivial judgment calls that do *not* change the design) → `<project>/DECISIONS.md` in the project repo.
- If an implementation decision reveals the design is wrong, pause and fix the design first; the entry then belongs in the designs repo.

---

## Scope boundaries

Each project has a scope. Stay inside it.

- If you notice a feature that "should" live in a different org project, don't add it to the wrong one — open an issue on the right repo instead.
- The cross-project scope map lives in [designs/README.md](https://github.com/Unguibus/admin/blob/main/designs/README.md). When in doubt, check there.
- Explicit out-of-scope calls (see e.g. unguibus's "event-driven execution, not session management") are load-bearing. Don't quietly relax them.

---

## One maintainer per project

Every project repo in the Unguibus org has **exactly one maintainer**. The org is deliberately structured this way — no multi-maintainer projects, no review-for-the-sake-of-review ceremony. When a project grows beyond one maintainer's bandwidth, the heavy subsystems are split out into their own project repos with their own single maintainers, each consumed as a dependency. The PR-and-approval dance exists to catch one reviewer's mistakes with another's eyes; with one person in the loop, the ceremony is cost without benefit.

Practical consequences:

- **Direct commits to `main` are the default.** Maintainers commit with conventional-commit messages and push.
- **PRs are optional self-review tools.** Reach for a PR when the change is large enough to want a self-review pass, when surfacing work-in-progress to the designs layer (a PR is a natural artifact to link from a design discussion), or when you want CI to run on a branch before touching `main`. No approval is required to self-merge.
- **CI is the hard gate.** Biome + test MUST be green on `main`. Red CI is a blocker regardless of how the change landed.
- **Commit hygiene still matters.** A clean direct-commit history on `main` is easier to review-after-the-fact than a series of squashed PRs. Small, well-named, conventional-commit messages.
- **No branch protection required.** Since there's no "must go through PR" rule, `main` does not need GitHub branch-protection approval gates. Protection against accidental force-pushes is still reasonable — configure per project if desired.

### Bootstrap

New project repos MUST land their skeleton as an explicit first commit:

1. **Bootstrap commit** — `README.md`, `LICENSE`, `CHANGELOG.md` (with `[Unreleased]`), `package.json` at `0.0.0`, `biome.json`, `tsconfig.json`, `.github/workflows/ci.yml`. CI green when it lands.
2. **Slices thereafter** — one meaningful layer per commit (schema, service, API surface). Each slice independently reviewable in the git log.

Don't fold the skeleton into the first feature slice — it muddies the diff and makes the feature history harder to read.

### Review when it happens

Reviews — self-reviews on your own PR, or design-layer reviews when an agent working in the designs repo notices something worth flagging — focus on: correctness, adherence to the design, scope fit, tests, changelog entry. Reviewers suggest rather than rewrite (let the author apply changes). Nitpicks are marked `nit:` and may be declined without explanation.

---

## Issues

- One issue per distinct problem. Don't bundle unrelated reports.
- Bug reports include: expected, actual, reproduction steps, environment (OS, Bun version, project version).
- Feature requests reference the design doc if the feature is in-scope, or make the case for a design change if not.

---

## Cross-project coordination

When a change in one project affects another (e.g. a breaking unguibus API change affects clawbby):

1. Land the change in the downstream project's *interface* first, behind a feature flag or new version.
2. Land the consuming change in the other project, pinning to the new version.
3. Remove the old interface once all consumers have migrated.

Never break `main` of a consuming project with an upstream change.

---

## Responsibilities by role

**Designer / architect** (scope: ops, process, designs)
- Owns design docs, process docs, and ops actions (repo creation, renames, visibility).
- Does *not* write content in project repos (READMEs, LICENSE, code) — that's the project team's work.
- Communicates decisions that affect project repos via this repo (processes) or designs.

**Implementer / project maintainer**
- Owns their project's repo: code, README, CHANGELOG, tests, LICENSE (following the org default from [repos.md](./repos.md)).
- Adheres to processes defined here; pushes back through this repo if a process is impractical.
- Updates the project's DECISIONS.md when implementation surfaces non-trivial design refinements.

**Reviewer**
- Any org member can review any project's PRs.
- Final approval comes from the project maintainer.
