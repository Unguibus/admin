# Source control

## Commits: Conventional Commits

```
<type>[optional scope]: <description>
```

Types: `feat` `fix` `docs` `test` `refactor` `perf` `build` `ci` `chore` `revert`

Breaking changes: `feat!: ...` + `BREAKING CHANGE:` footer → major bump.

Description: imperative, lowercase, no trailing period, ≤72 chars.

## Branching

Direct commits to `main` by default. Use a branch when you want a self-review pass. Branch names: `<type>/<short-description>`. PR merges are squash-merges.

## Versioning: SemVer

`MAJOR.MINOR.PATCH`. New repos start at `0.0.0`; first tagged release is `v0.1.0`. Version source of truth: `package.json`. Git tags: `v<version>`.

## Changelog: Keep a Changelog

`CHANGELOG.md` at repo root. One `[Unreleased]` section; move to `[<version>] - <date>` on release. Categories: `Added` `Changed` `Deprecated` `Removed` `Fixed` `Security`. One bullet per user-visible change, not per PR. Every feat/fix updates `[Unreleased]`.

Release steps: move entries → bump `package.json` → commit `chore(release): v<version>` → tag → push.

## Hard rules

- No amend/force-push on `main` or shared branches.
- No `--no-verify`.
