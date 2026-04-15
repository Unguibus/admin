# Repos

## Every project repo contains

1. `README.md` — what it is, how to build/test/run, pointer to design doc and processes
2. `LICENSE` — MIT, `Copyright (c) <year> Unguibus`
3. `CHANGELOG.md` — Keep a Changelog format
4. `package.json` with `version` matching the git tag on release
5. `biome.json`
6. `.github/workflows/ci.yml` — Biome + `bun test` on PRs and `main` pushes
7. `tsconfig.json` with `strict: true`

## Monorepo layout

Packages under `packages/<name>/`. Root files still required. Single `biome.json` and `CHANGELOG.md` at root. Per-package `tsconfig.json` extends root. CI runs from root.

## Licensing

Default MIT. Changing away from MIT requires a DECISIONS.md entry.

## Org structure

```
<workspace>/
  management/     ← ideas, designs, specs, processes, personas
  unguibus/
  clawbby/
  clawnchpad/
  sidle/
```

## Legacy repos

Superseded repos: rename `legacy-<name>`, make private, archive if dormant.

## Org profile

`.github/profile/README.md` — short landing card pointing at `designs/README.md`. Create when the org has 4+ public repos or external traffic.
