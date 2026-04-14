# clawnchpad

> **Status: dormant.** Brainstorming artifact from an early ideation round, not active design work. Kept for historical reference only. Active projects in this repo are `unguibus/` and `sidle/`.

An Electron app and CLI for discovering and resuming Claude Code sessions.

---

## What it does

Clawnchpad reads Claude's local state files to discover all known sessions across projects. From there you can browse them and resume any session in an embedded terminal inside the app.

### Session Discovery

Claude stores session state in a platform-specific location:
- **Linux:** `~/.claude/projects/`
- **macOS:** `~/.claude/projects/`
- **Windows:** `%USERPROFILE%\.claude\projects\`

Clawnchpad scans these directories to enumerate sessions, extract metadata (project path, last activity, session name), and present them for browsing.

---

## Components

### Electron App

- Discovers all Claude sessions from local state files
- Browse sessions by project, recency, or status
- Resume any session in an embedded terminal (spawns default shell: bash/zsh on Linux/macOS, PowerShell on Windows)

### CLI

Designed for scripting and automation:

- List discovered sessions (JSON output)
- Resume a session by ID or project path
- Scriptable session selection for use in shell pipelines and integrations

---

## Relationship to sidle

Clawnchpad is a consumer of sidle — session discovery, metadata extraction, and resume are sidle's responsibilities, not clawnchpad's. Clawnchpad provides the UI (Electron app and CLI) over sidle's API. Sidle does not (and should not) know about clawnchpad; the dependency is one-way.

No dependency on unguibus — clawnchpad is orthogonal to the event-driven automation story.
