# Tooling

- **Runtime/package manager:** Bun (latest stable). Use Bun-native APIs; no Node polyfills.
- **Tests:** `bun test`. Files co-located as `*.test.ts` or grouped under `tests/`.
- **Lint/format:** Biome. `bunx biome check .` / `bunx biome check --write .`. No Prettier, no ESLint.
- **Build:** `bun build`. CLIs via `bun build --compile`.
- **TypeScript:** `strict: true`. No loose JS in `src/`.
- **CI:** `bunx biome check .` + `bun test`, latest Bun on `ubuntu-latest`. Expand the matrix only when there's a concrete reason.
