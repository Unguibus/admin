# ideas

Parking lot for concepts that aren't part of any project's design yet but might be worth pulling forward later.

This repo sits **upstream** of [designs](https://github.com/Unguibus/management/tree/main/designs). Content here is explicitly non-normative, non-committal, and free-form. Nothing in this repo is load-bearing; nothing here has been decided.

---

## Pipeline

```
ideas ──→ designs ──→ specs ──→ engineering
 maybe    why/what    MUST/     code that
 someday  rationale   SHOULD    satisfies
                      MAY       the spec
```

- **ideas** (this repo) — rough notes, half-thoughts, sketches, "what if we…". No commitment, no scope, no schedule.
- **[designs](https://github.com/Unguibus/management/tree/main/designs)** — architecture and intent for projects the org has committed to. Discursive but decided.
- **[specs](https://github.com/Unguibus/management/tree/main/specs)** — normative requirements.
- **Engineering** — code in each project repo.

Graduation is one-way: an idea either gets promoted into a design doc (at which point it's deleted from here or stubbed as "moved to designs/…") or stays put until the next time it's worth thinking about. Ideas never flow back — once something is in designs/ it's owned there, not here.

---

## Structure

One subdirectory per project-ish area (mirrors `designs/` loosely, but don't force it — ideas often predate the project they'd belong to):

```
ideas/
  unguibus/
    <topic>.md
  <future-project>/
    <topic>.md
  unsorted/
    <topic>.md
```

- Use `unsorted/` for ideas that don't clearly belong to any existing project yet.
- File names are topical, not dated — `event-replay.md`, not `2026-04-12-thoughts.md`.
- One idea per file unless multiple ideas genuinely cohere.

---

## Format

Loose. An idea doc is a Markdown file with whatever structure the idea needs. Common shape:

```markdown
# <idea title>

**Status:** sketch | developing | ready-to-promote | shelved

One-paragraph summary of the idea.

## Why this might matter
...

## What it might look like
...

## Open questions
...

## Related
- (links to design docs, other ideas, external refs)
```

No RFC 2119 keywords, no DACI entries, no version bumps. If an idea starts demanding that kind of rigor, it's ready to graduate into a design doc.

---

## Graduation

When an idea is ready to become part of a project's design:

1. Open a design-repo PR that adds the idea's content to the relevant `designs/<project>/DESIGN.md` (or creates a new project directory).
2. In the same PR (or a follow-up), either delete the idea file here or replace its contents with a one-line stub: `Moved to [designs/<project>/DESIGN.md §<section>](…)`.
3. If the idea is shelved rather than promoted, mark its `Status:` as `shelved` and leave a one-paragraph note explaining why — future-you will want to know whether to reopen or leave alone.

---

## For contributors

- **Writing an idea** — low bar. A short note is better than no note. You don't need approval to add files here.
- **Reading ideas** — assume nothing is decided. Don't treat idea content as authority.
- **Promoting an idea** — do so via the designs repo, not by adding rigor here.

---

## What does *not* live here

- Architecture for committed projects → [designs](https://github.com/Unguibus/management/tree/main/designs).
- Normative requirements → [specs](https://github.com/Unguibus/management/tree/main/specs).
- Conventions and governance → [processes](https://github.com/Unguibus/management/tree/main/processes).
- Bug reports, feature requests on existing projects → the relevant project repo's issues.
