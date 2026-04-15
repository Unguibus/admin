# admin ops

## Discipline differences (org-level repos vs project repos)

Relaxed for `management/`, `designs/`, `specs/`, `processes/`:
- No bootstrap PR requirement — direct commit to `main`
- No `CHANGELOG.md` required (except `specs/`, which SHOULD have one)
- No `package.json` / Biome / tsconfig / CI unless source files are added
- `LICENSE` still required

## Default branch

Always `main`. If init produces `master`: `git branch -m master main`.

## Repo creation checklist

```bash
gh repo create unguibus/<name> --public --description "<one-liner>" --clone
```

1. Verify default branch is `main`
2. Add: `README.md`, `LICENSE`, `CLAUDE.md`, role-specific content files
3. First commit: `chore: initial commit`
4. Push to `main`
