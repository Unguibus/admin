# admin

Ops and governance procedures for org-level repos. The rest of `processes/` describes how *project* repos operate; this subdirectory describes how the **admin** (the person or group creating repos, managing org structure, and maintaining designs/specs/processes themselves) operates.

---

## What counts as an org-level repo

Per [repos.md](../repos.md):

- `designs` — design docs and org overview
- `specs` — normative specifications
- `processes` — conventions and governance (this repo)
- `.github` — org profile repo (when it exists)

Project repos (`unguibus`, `clawbby`, `clawnchpad`, `sidle`, …) are not org-level — they follow the full project-repo discipline.

---

## Discipline differences: org-level vs project

Most rules in the rest of `processes/` apply identically to org-level repos — Conventional Commits, Keep a Changelog (where applicable), SemVer (where applicable), no force-push to `main`. But some rules are relaxed:

- **Bootstrap PR requirement** — does not apply to org-level repos. Initial content is a direct commit to `main`; there is no "Phase 1 skeleton vs feature slice" distinction to preserve. Ongoing changes also commit directly to `main` per the org's "One maintainer per project" rule ([workflow.md](../workflow.md)).
- **Branch protection** — not required. Force-push protection on `main` is a reasonable safety net if the admin wants it, but there are no required-approval gates since admin is always the sole maintainer.
- **CHANGELOG.md** — not required on `designs` / `processes` (they don't ship releases). `specs` SHOULD carry one because spec versions bind to project versions; see [source-control.md](../source-control.md).
- **package.json / tooling** — not required. These repos are documentation, not code. `biome.json` / `tsconfig.json` / CI are skipped unless we add actual source files.
- **LICENSE** — still required. Default MIT per [repos.md](../repos.md).

---

## Default branch

All org repos (org-level and project) MUST use `main` as the default branch. If `gh repo create` or `git init` produces `master` locally, rename before the first commit:

```bash
git branch -m master main
```

The GitHub remote's default branch is set at repo creation (`gh repo create` respects the local git config); if it ends up as `master`, change it in repo Settings → General → Default branch before pushing.

---

## Repo creation checklist

When creating a new org repo:

1. `gh repo create unguibus/<name> --public --description "<one-liner>" --clone`
2. Clone lands in the workspace next to other org repos (sibling layout per [claude-md.md](../claude-md.md)).
3. Verify default branch is `main` (rename if needed; see above).
4. Populate:
   - `README.md` — one-paragraph overview + pointer to the pipeline / relevant sibling repos.
   - `LICENSE` — MIT (default).
   - `CLAUDE.md` — per [claude-md.md](../claude-md.md) per-repo-role template.
   - Role-specific files (CHANGELOG for specs, content files for designs/processes).
5. First commit: `chore: initial commit` or `feat: initial <scope>` if content is substantive. Direct push to `main` is the default per the one-maintainer rule.

---

## Renames, visibility, archival

Per [repos.md](../repos.md):

- Superseded repos are prefixed `legacy-` and made private.
- Archived when no one is looking at them anymore.
- These ops actions MAY be performed by the admin unilaterally; log the decision in this file only if the rename sets a new pattern (e.g. a new prefix convention).

---

## Admin identity

The "admin" role is whoever is currently driving org-level structure — repo creation, process-doc authoring, scope calls. In small-scale operation this is one person; if it grows to multiple, we establish a CODEOWNERS-based approval flow at that point, not before.
