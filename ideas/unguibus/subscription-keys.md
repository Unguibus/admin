# Subscription keys beyond session id

**Status:** sketch

Today a subscription binds an event pattern to a `sessionId`. That means the subscription dies (or goes dormant) when the session is forked, replaced, or superseded by a newer session in the same project. Two other subscription keys might be worth supporting:

## Agent name

Let a subscription bind to a named *agent* instead of a specific session. An "agent" here is a logical identity (e.g. `reviewer-unguibus`, `gh-commit-watcher`) that may span many session ids over time — the latest session wearing that name receives events matching the subscription.

**Why this might matter**
- Session ids are ephemeral (compaction, fork, takeover). Subscriptions keyed to them churn alongside.
- Agent identities are stable across restarts — an operator thinks about "the reviewer agent", not "session abc123".
- Makes the pipeline model cleaner: chaining is `agent → agent`, not `session → session`.

**Open questions**
- How is the agent-name → current-session mapping established? Set on session start (hook carries a name), claimed via an MCP call (`become_agent "reviewer-unguibus"`), or declared in config?
- What happens when two live sessions claim the same agent name? Last write wins? Reject? Fan-out?
- Does the agent name outlive the session, or is it invalidated on `SessionEnd`?

## Directory (via `--continue`)

Let a subscription bind to a project directory. Delivery targets "whichever session `claude --continue <dir>` would resume" — the most-recently-active session in that cwd.

**Why this might matter**
- Matches how humans think about Claude sessions: "the session in `~/code/foo`", not a hash.
- `claude --continue` already has this directory → session lookup built in; reusing it keeps us aligned with Claude's mental model.
- For connectors that fire on filesystem events (e.g. "files changed in `~/code/foo`"), directory-keyed subscriptions are the natural pairing.

**Open questions**
- Does unguibus resolve the directory → session on every claim (expensive, always current) or cache it (cheap, stale)?
- What if the most recent session in the directory was launched `--bare` or `--no-session-persistence`? Skip and find the next?
- Does this require shelling out to Claude, or reading `~/.claude/projects/` directly? (Feels like the latter — but that edges toward clawnchpad scope.)
- Cross-project scope check: session *discovery* is explicitly out of unguibus scope. Directory-keyed subscriptions lean on discovery without owning it — is that OK, or does it invite scope creep?

## Related
- `designs/unguibus/DESIGN.md` §Components/Actions — current subscription surface (all session-id keyed)
- `designs/unguibus/DESIGN.md` scope statement — "event-driven execution, not session management"
- clawnchpad (session discovery / resume) — territorially owns directory → session lookup
