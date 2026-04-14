# Repos

Conventions for what every Unguibus-org repo contains and how the org itself presents.

---

## Every project repo contains

At minimum, every public project repo in the Unguibus org has:

1. **`README.md`** — project landing doc. Owned by the project team. Contents:
   - What the project is (one-liner, matches the entry in `designs/README.md`)
   - How to build, test, and run it
   - Pointer to the design doc: `See designs/<project>/DESIGN.md`
   - Pointer to contribution conventions: `See Unguibus/processes`
   - License badge or reference

2. **`LICENSE`** — see "Licensing" below.

3. **`CHANGELOG.md`** — Keep a Changelog format. See [source-control.md](./source-control.md).

4. **`package.json`** (or language equivalent) with a `version` that matches the git tag on release.

5. **`biome.json`** — see [tooling.md](./tooling.md).

6. **`.github/workflows/ci.yml`** — runs `bunx biome check .` and `bun test` on PRs and pushes to `main`.

7. **`tsconfig.json`** with `strict: true`.

Project teams may add more (CONTRIBUTING.md, CODE_OF_CONDUCT.md, etc.) but the above is the minimum bar.

### Monorepo layout

A project repo MAY host multiple packages (e.g. a server plus a UI) under `packages/<name>/`. When it does:

- All the required top-level files above still live at the **repo root**: `README.md`, `LICENSE`, `CHANGELOG.md`, `biome.json`, `tsconfig.json`, `.github/workflows/ci.yml`, and the root `package.json` (typically with a workspaces field).
- Each package directory has its own `packages/<name>/package.json` with a scoped name (e.g. `@unguibus/server`, `@unguibus/console`).
- Per-package `tsconfig.json` files MAY exist; they SHOULD extend the root `tsconfig.json` rather than redeclare settings.
- `biome.json` is single-source at the repo root — one formatter/linter config covers every package.
- CI runs once at the root and covers all packages (`bunx biome check .` from root sees everything; `bun test` runs across workspaces).
- The single `CHANGELOG.md` at the root covers all packages; entries MAY use `[<package>]` prefixes when the scope isn't obvious from context.

Tool choice for workspace wiring (Bun workspaces, npm workspaces, etc.) is a project-level decision; the layout above is what's normative.

---

## Licensing

**Default: MIT.**

- Every public project repo has a `LICENSE` file at the root containing the MIT license text with the current year and `Copyright (c) <year> Unguibus` (or a more specific attribution if the project has individual authors who prefer their name).
- Private repos don't require a LICENSE file, but if they may go public later, include MIT from the start.
- Changing a project's license away from MIT requires explicit approval from the org; document the decision in the project's DECISIONS.md and in this file if the exception becomes a pattern.

---

## Org structure

Repos in the Unguibus org fall into three categories:

**Admin**
- `admin` — ideas, designs, specs, and processes in one repo. Public. Previously four separate repos (`ideas`, `designs`, `specs`, `processes`); consolidated to reduce coordination surface. See `admin/README.md` for the layout.

**Project repos**
- One repo per project (e.g. `unguibus`, `clawbby`, `clawnchpad`, `sidle`). Visibility per project — most are public, any exceptions are project-specific decisions.

**Meta / profile**
- `.github` — org profile repo, if it exists. Contains `profile/README.md` rendered at github.com/Unguibus. See "Org profile" below.

### The ideas → design → spec → engineering pipeline

```
ideas ──→ designs ──→ specs ──→ engineering
 maybe    why/what    MUST/     code that
 someday  rationale   SHOULD    satisfies
                      MAY       the spec
```

All four upstream layers live as subdirs in the `admin` repo (`admin/ideas/`, `admin/designs/`, `admin/specs/`, `admin/processes/`); **engineering** lives in each project repo.

- **ideas** is a non-normative parking lot; nothing here is committed. Graduation into designs is a file move within `admin/` (previously a cross-repo PR).
- **designs** evolves through discussion; captures intent and architecture.
- **specs** distills design into normative, testable requirements (RFC 2119 keywords). Specs are the contract an implementer reads and tests verify.
- **engineering** (in each project repo) implements against the spec.

Changes ripple downstream: a design change may trigger a spec change, which may require engineering work. Changes do not silently ripple upstream — if engineering finds a spec wrong, pause and fix the spec first; if the spec exposes a bad design, pause and fix the design.

---

## Org profile

GitHub renders `<org>/.github/profile/README.md` at the top of the org's landing page (github.com/Unguibus). When the org has something worth pointing external visitors at, we create this repo and the profile README.

**Policy:**

- The `.github` repo is public.
- `profile/README.md` is short — a landing card, not a treatise. It points at [designs/README.md](https://github.com/Unguibus/admin/blob/main/designs/README.md) as the authoritative overview and at the main project repos for deep dives.
- Authoritative content stays in designs; profile/README.md is a pointer, not a copy. Updates to the project list go in designs first; the profile README is touched only when the landing-card framing itself changes.

**When to create it:** when there's external traffic to the org page that isn't already oriented from another source. Rule of thumb: once the org has 4+ public repos, or once external contributors are landing on the org page without context. Until then, designs/README.md carries the overview solo.

---

## Legacy repos

Superseded or spike repos are renamed with a `legacy-` prefix and made private:

- `legacy-<original-name>`
- Private visibility
- Archived if no one is looking at them anymore (Settings → "Archive this repository")

The `legacy-` prefix makes the repo list at github.com/Unguibus self-documenting: active work is unprefixed, superseded work is visibly demoted.

**When to legacy-prefix:**
- The repo represented an earlier spike or approach that has been absorbed into a new project.
- The repo is no longer the source of truth for its domain.
- The repo's content is preserved for reference but not maintained.

**When NOT to legacy-prefix:**
- The repo is actively maintained but hasn't shipped yet.
- The repo is a dependency of active work, even if it's unchanged.

---

## Repo ownership

- Each project repo has a named maintainer (recorded in its README or CODEOWNERS).
- Org-level repos (designs, processes, .github) are maintained collectively.
- Ops changes (repo creation, rename, visibility, archival) are coordinated across the org and logged via commits to `processes` when they establish new conventions.
