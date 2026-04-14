# Source control: commits, versioning, changelog

Strict adherence to standards — we use well-known specs rather than invented conventions, so tooling integrates cleanly and there's no ambiguity.

---

## Commit messages: Conventional Commits

We follow **[Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)**.

Format:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

Allowed types (closed set, not extensible without updating this doc):

- `feat` — new feature (minor version bump)
- `fix` — bug fix (patch version bump)
- `docs` — documentation only
- `test` — adding or updating tests
- `refactor` — code change that neither adds a feature nor fixes a bug
- `perf` — performance improvement
- `build` — build system, dependencies, tooling config
- `ci` — CI configuration
- `chore` — housekeeping that doesn't fit above (rare; prefer a more specific type)
- `revert` — reverts a previous commit

**Breaking changes** use `!` before the colon (`feat!: ...`) AND include a `BREAKING CHANGE:` footer describing the break. Breaking changes force a major version bump.

**Scope** (parenthesized after the type) is optional but encouraged for multi-component repos. Examples: `feat(server):`, `fix(cli):`, `docs(mcp):`. Pick scope names that match your project's top-level module/dir names and stay consistent.

**Description** is imperative mood, lowercase, no trailing period. Under ~72 chars.

**Body** (optional, blank line after description) explains *why*. The diff shows *what*.

**Footers** use git-trailer format (`Token: value`). Standard ones:
- `BREAKING CHANGE: <description>` — for major version bumps
- `Refs: #<issue>` — issue references
- `Co-Authored-By: Name <email>` — co-authors

Examples:

```
feat(server): add connector timeout config

Each [[connectors]] entry now accepts an optional `timeout` (default 30s);
exceeding it kills the process and counts as a failure. Closes the
"hung curl" footgun where a stuck connector blocked its slot forever.

Refs: #42
```

```
fix(cli): resolve exit code 1 on successful claim

The claim command returned 0 only when events existed; empty claims
returned 1. Now both empty and non-empty successes exit 0; 1 is reserved
for operational failures.
```

```
feat(server)!: rename `lastUpdated` to `watermarkAt` in API responses

BREAKING CHANGE: `GET /sessions/:id` now returns `watermarkAt` instead
of `lastUpdated`. Clients must update. The DB column is unchanged.
```

---

## Branching

- `main` is the release branch. Every project has a single maintainer who commits directly to `main` by default (see [workflow.md](./workflow.md) "One maintainer per project").
- Feature branches and PRs are optional self-review tools, used when a change benefits from a self-review pass or needs to be visible at the designs layer. Branches are named `<type>/<short-description>` (e.g. `feat/connector-timeout`, `fix/cli-exit-code`), lowercase-hyphen-separated.
- When PRs are used, PR titles follow the same Conventional Commits format as the resulting squash-merge commit message, and merges are squash-merges — no merge commits on `main`.

---

## Versioning: Semantic Versioning

We follow **[Semantic Versioning 2.0.0](https://semver.org/)**.

- `MAJOR.MINOR.PATCH`
- **MAJOR** — incompatible API / CLI / on-disk format changes (anything that breaks existing integrations)
- **MINOR** — backward-compatible functionality additions
- **PATCH** — backward-compatible bug fixes

Pre-1.0.0 projects (`0.y.z`) may break anything on a minor bump — but still follow the rule that *patch* bumps are strictly bug fixes. Don't sneak breaking changes into patch releases even pre-1.0.

**Version source of truth** is `package.json` `version`. Git tags match: `v<version>` (e.g. `v0.3.1`).

In a monorepo (per [repos.md](./repos.md) "Monorepo layout"), the **root** `package.json` version is authoritative. Per-package `packages/<name>/package.json` `version` fields MUST match the root version on every release — packages version and tag together, not independently. There is one git tag per release, matching the root version.

**Version bumps are strict.** A release PR that adds a feature without bumping minor, or introduces a breaking change without bumping major, is a bug — reject and ask for a correct bump.

### Initial version

New project repos start at `0.0.0` with a `CHANGELOG.md` containing only an `[Unreleased]` section. The first tagged release is `v0.1.0`, cut when the project crosses a concrete "usable end-to-end" milestone defined by the project team.

- `0.0.0` cleanly says "nothing shipped yet" — SemVer's 0.y.z dev phase is for after the first release, not before it.
- Pre-release accumulation goes under `[Unreleased]` per Keep a Changelog; entries move to `[0.1.0] - <date>` at first tag.
- Don't start at `0.1.0` from commit 1 (implies shippable) or patch-bump through early dev (muddles SemVer — patch is for bug fixes on released versions).

---

## Changelog: Keep a Changelog

Every project maintains a `CHANGELOG.md` at the repo root following **[Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/)**.

Structure:

```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- ...

### Changed
- ...

### Fixed
- ...

## [0.2.0] - 2026-04-15

### Added
- `timeout` field on `[[connectors]]` entries (default 30s).

### Changed
- Connector command failures now surface via `service.unguibus.connector-failed.<name>` after 3 consecutive failures.
```

Categories (exactly these, in this order when present): `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`.

**Every PR that changes user-visible behavior updates `[Unreleased]`.** No exceptions — if the change has no user-visible effect, it doesn't need a changelog entry, but most feat/fix commits do.

**Granularity: one bullet per user-visible change, not per PR.** Three PRs that together ship one coherent capability produce one bullet; three PRs that ship three distinct things produce three bullets. A later PR MAY edit an earlier PR's `[Unreleased]` bullet to absorb its change rather than adding a duplicate bullet — this is the one exception to the "no retroactive edits" rule, and only applies while the entry is still under `[Unreleased]`.

On release:
1. Move `[Unreleased]` entries under a new `[<version>] - <YYYY-MM-DD>` heading.
2. Bump `package.json` version.
3. Commit: `chore(release): v<version>`.
4. Tag: `git tag v<version>`.
5. Push commit + tag; GitHub Release body mirrors the changelog section.

Automation (release-please, changesets, or similar) is allowed but not required. What matters is that `CHANGELOG.md` reflects what shipped.

---

## No skipping

- Never amend or force-push commits that are on `main` or a shared branch.
- Never bypass hooks (`--no-verify`) or signing (`--no-gpg-sign`) except with explicit user consent on a specific commit.
- Never edit `CHANGELOG.md` retroactively to fix a historical mistake — add a follow-up entry instead.
