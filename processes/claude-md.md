# CLAUDE.md conventions

## Workspace layout

`management/` sits next to project repos under a shared parent. Cross-repo `@../management/...` imports resolve relative to the importing file — the sibling layout is what makes them work.

## Personas

`management/personas/` contains role-specific behavior definitions. Each persona `@`-imports the processes it uses and defines the agent's responsibilities and directives for that role.

- `management/personas/admin.md` — process-manager loop, design/doc ownership, no product code
- `management/personas/dev.md` — implement against spec, pause on contradictions, log decisions

## Templates

**`management/CLAUDE.md`**
```
@./personas/admin.md
```

**`management/ideas/CLAUDE.md`, `management/designs/CLAUDE.md`, `management/specs/CLAUDE.md`**
```
@../personas/admin.md
```

**Project repos**
```
@../management/personas/dev.md
@../management/designs/<project>/DESIGN.md
@../management/specs/<project>/README.md
```

Add per-spec `@` lines as `specs/` fills in. Project teams may add project-specific content below the imports.

## Size threshold

Above ~40k characters, drop the `@`-import and reference the path by name instead — the agent reads it on demand.

## Keeping imports current

A commit adding a file to `management/processes/` MUST also add it to `ALL.md`. On session start in any repo importing `ALL.md`, compare the import list against actual `.md` files in `management/processes/` — flag any mismatch.

Never inline content. Always import.
