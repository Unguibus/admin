# management

Org-level artifacts for the [Unguibus](https://github.com/Unguibus) org. One repo, four layers: ideas (parking lot), designs (why and what), specs (MUST/SHOULD/MAY), processes (how we work).

Previously split across `ideas/`, `designs/`, `specs/`, and `processes/` repos; consolidated here to reduce the cross-repo coordination surface for drive-by contributors and to keep related edits in a single commit.

---

## Layout

```
management/
  ideas/       — pre-design parking lot ("maybe someday"). Non-normative.
  designs/     — architecture, intent, rationale ("why and what"). Discursive.
  specs/       — normative MUST/SHOULD/MAY statements distilled from designs.
  processes/   — tooling, commit style, workflow, repo conventions, CLAUDE.md rules.
  personas/    — agent role definitions imported by CLAUDE.md files.
```

Each subdir is the authoritative home for its layer. Entry points:

- **[designs/README.md](./designs/README.md)** — the project catalog. Start here if you want the overview.
- **[processes/README.md](./processes/README.md)** — how the org works. Start here for tooling, commit style, and workflow rules.
- **[specs/README.md](./specs/README.md)** — testable contracts implementations satisfy.
- **[ideas/README.md](./ideas/README.md)** — the parking lot.

---

## Pipeline

```
ideas ──→ designs ──→ specs ──→ engineering
 maybe    why/what    MUST/     code in
 someday  rationale   SHOULD    project repos
                      MAY
```

Promotion between layers was previously a cross-repo PR; now it's a file move within `management/`. The rule is unchanged: changes ripple downstream automatically, but never silently ripple upstream — if engineering finds a spec wrong, pause and fix the spec first; if the spec exposes a bad design, pause and fix the design.

---

## Project repos

Engineering lives in **separate per-project repos** — one repo per project, each with its own single maintainer:

- [unguibus](https://github.com/Unguibus/unguibus) — local event-driven execution service
- [clawbby](https://github.com/Unguibus/clawbby) — chat-room UI over unguibus
- [clawnchpad](https://github.com/Unguibus/clawnchpad) — Claude Code session browser
- [sidle](https://github.com/Unguibus/sidle) — Claude Code session relocator

Project repos import this repo's processes and their own design/spec docs via CLAUDE.md. See [processes/claude-md.md](./processes/claude-md.md) for the import convention.

---

## License

MIT. See [LICENSE](./LICENSE).
