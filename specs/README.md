# specs

Normative specifications for projects in the [Unguibus](https://github.com/Unguibus) org.

Specs are the stable surface an implementer reads to know *exactly what must be true*. They sit between design (why and what) and engineering (how), and they're the contract that tests verify against.

---

## Pipeline

```
designs ──→ specs ──→ engineering
 why/what    MUST/     code that
 rationale   SHOULD    satisfies
             MAY       the spec
```

- **[designs](https://github.com/Unguibus/management/tree/main/designs)** — architecture, intent, rationale. Prose-heavy, evolves through discussion.
- **specs** (this repo) — normative requirements. Terse, testable, stable. What an implementer builds against.
- **Engineering** — code in each project repo. Satisfies the spec. Tests verify the spec.

Design changes ripple into spec changes; spec changes ripple into engineering. If you're changing a spec, you should know whether the design doc also needs updating. If you're changing engineering and no spec needs to move, you're fixing a bug or filling an unspecified gap.

---

## Structure

One subdirectory per project (mirrors `designs/`):

```
specs/
  unguibus/
    <spec-name>.md
  sidle/
    <spec-name>.md
  clawbby/
    <spec-name>.md
  clawnchpad/
    <spec-name>.md
```

Project subdirectories contain one or more `.md` spec documents. Split a spec into multiple files when a single doc would exceed a comfortable reading length or when distinct subsystems have distinct audiences (e.g. `api.md`, `storage.md`, `hooks.md` for unguibus).

Each project dir has a `README.md` indexing its specs.

---

## Format convention

Specs are Markdown with RFC 2119 / RFC 8174 normative keywords:

- **MUST** / **MUST NOT** — absolute requirements. Violation is a bug.
- **SHOULD** / **SHOULD NOT** — strong recommendation. Deviations require justification.
- **MAY** — truly optional.

Capitalize the keywords to make normative statements visually distinct from surrounding prose.

Each spec document includes at the top:

```markdown
# <spec name>

**Status:** Draft | Active | Superseded
**Applies to:** <project name> <version range, e.g. v0.1+>
**Supersedes:** <prior spec path, if any>

---

The key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY in this
document are to be interpreted as described in RFC 2119 and RFC 8174.
```

**API contracts** are embedded as TypeScript type definitions or JSON schema blocks. Pointers to source-of-truth files (e.g. `unguibus/src/types/events.ts`) are preferred once the implementation exists — the spec then references the file, and any drift is a bug against one or the other.

**State machines / lifecycles** use Mermaid diagrams where a picture clarifies; otherwise prose.

**Test obligations** — normative statements that are directly testable should be explicitly enumerated (e.g. "Implementations MUST reject events where `specversion` is not `"1.0"` with HTTP 400"). These are the statements CI must cover.

---

## Versioning

Specs use SemVer alongside the project version:

- A spec change that breaks an implementation is a **breaking spec change** and MUST coincide with a major bump of the project it applies to.
- Additive spec changes (new optional fields, new MAY statements) are minor bumps.
- Clarifications and typo fixes are patch bumps.

The spec document's `Applies to:` field records which project version(s) it's normative for. When a spec is superseded, the old document stays in the repo with `Status: Superseded` and a `Supersedes:` pointer in the new one — never delete historical specs.

---

## Relationship to design docs

A design doc says *"the agent loop uses a dirty flag to pace itself"* and explains why.

A spec says *"the `dirty` flag MUST be set by every mutation (`publish_event`, `subscribe`, `unsubscribe`, `tag`, `untag`) before the mutation returns a response. Implementations MUST read-then-clear the flag atomically within a single event-loop tick."*

Designs are discursive; specs are crisp. A single paragraph in a design doc can become a 3-page spec, or a 30-page design section can compress into five MUST statements. The mapping is rarely 1:1 and shouldn't be forced.

---

## For contributors

- **Writing a spec from scratch** — base it on the corresponding design doc. Cite which section of the design it normatively captures. If the design is ambiguous, resolve the ambiguity in the spec and update the design to match.
- **Editing a spec** — note whether the change is breaking / additive / clarifying. Bump the version appropriately when the next release ships.
- **Implementing against a spec** — the spec is the contract. If you find a contradiction, pause and fix the spec first. Don't ship implementations that silently diverge.
- **Testing a spec** — every MUST statement is a test target. SHOULD statements SHOULD have tests too, but may be omitted with justification.
