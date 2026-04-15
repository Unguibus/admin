# Workflow

## Pipeline

```
ideas → designs → specs → engineering
```

- **ideas** — non-committal parking lot. Graduation = file move to `designs/`.
- **designs** — why and what. Architecture, intent, rationale.
- **specs** — normative MUST/SHOULD/MAY distilled from designs. Testable.
- **engineering** — code in each project repo that satisfies the spec.

Changes ripple downstream. Never silently ripple upstream — if code contradicts the spec, fix the spec first (or fix the code); if the spec contradicts the design, fix the design first.

## When to pause

- **Code contradicts spec** → pause. Fix spec or fix code. Don't silently diverge.
- **Spec contradicts design** → pause. Fix design, re-derive spec.
- **Design has a gap** → fill it in the spec, update the design to match.

Heuristic: *if I got this wrong, would the design doc need to change?* If yes → pause. If no → proceed.

## DECISIONS.md

Log non-trivial decisions that future-you would want to understand.
- Architecture/scope decisions → `designs/<project>/DECISIONS.md`
- Implementation refinements → `<project>/DECISIONS.md` in the project repo

## One maintainer per project

Direct commits to `main`. PRs are optional self-review tools. CI is the hard gate — Biome + tests must be green.

### Bootstrap commit

First commit contains: `README.md`, `LICENSE`, `CHANGELOG.md`, `package.json` at `0.0.0`, `biome.json`, `tsconfig.json`, `.github/workflows/ci.yml`. CI green when it lands.

## Scope

Stay inside each project's defined scope. Cross-scope features go as issues on the right repo.
