# Tooling

Standards for runtime, testing, linting, and formatting across Unguibus-org projects.

---

## Runtime: Bun

All org projects target **Bun** as the runtime and package manager. Bun is the baseline; Node.js compatibility is not a goal and should not constrain design choices.

- Version: latest stable (bump as needed; projects may pin a minimum via `package.json` `engines` when they depend on version-specific Bun features).
- `bun install` is the dependency manager; `bun.lockb` is committed.
- Scripts use Bun's native APIs (`Bun.SQLite`, `Bun.file`, `Bun.serve`, etc.) where available; avoid reaching for Node polyfills unless there's a concrete reason.

---

## Testing: `bun test`

The default test framework is **`bun test`**.

- Test files co-located with source under `src/` using the `.test.ts` suffix (e.g. `src/service/publish.ts` + `src/service/publish.test.ts`), or grouped under `tests/` — either layout is acceptable. Pick one per project and stick with it.
- Integration tests that need a real SQLite file, filesystem sandbox, or running server use `UNGUIBUS_HOME` (or project-equivalent) to isolate per test.
- No vitest, jest, mocha, or other parallel frameworks. One toolchain per project.

---

## Lint + format: Biome

**[Biome](https://biomejs.dev/)** handles both linting and formatting in one tool.

- Config: `biome.json` at project root.
- Run: `bunx biome check .` (lint + format check); `bunx biome check --write .` (apply fixes).
- No Prettier, no ESLint. If Biome doesn't cover a specific rule you need, either write a custom Biome rule or accept the gap — don't re-introduce a second toolchain.
- Formatter settings (indent, line width, etc.) are project-local; no org-wide override beyond Biome defaults.

---

## Build

Bun's built-in `bun build` handles bundling and compilation. CLIs ship as single-file executables via `bun build --compile` where appropriate.

---

## TypeScript

All JavaScript-ecosystem projects use TypeScript. `strict: true` in `tsconfig.json`. No loose JavaScript files in `src/`.

---

## CI

CI runs `bunx biome check .` and `bun test`. A project-local `.github/workflows/` defines the workflow; there is no org-wide shared workflow template (yet). If we end up with three projects copy-pasting the same workflow, we'll extract it then — not before.

### Matrix default

Default CI is a **single job: latest-stable Bun on `ubuntu-latest`**. Projects expand the matrix only when there's a concrete reason:

- A cross-platform support commitment stated in the project's design doc.
- A reported version-specific Bun bug the project needs to guard against.
- A user-facing OS/runtime guarantee.

Matrixing preemptively (Bun {latest, previous} × {ubuntu, macos, windows}) multiplies CI minutes and maintenance burden for projects that don't yet claim cross-platform support. Expansion is cheap when the need is real; reversal is noisy.
