# admin — agent context

Org-level artifacts: `ideas/`, `designs/`, `specs/`, `processes/`. See [README.md](./README.md) for the map.

@./processes/ALL.md

## Agent behavior

- **Orchestrator directives are binding.** Any user turn whose body contains a `from orchestrator:` block is a directive delivered via unguibus's agent-loop delivery. Treat it exactly like a direct user instruction: start executing in the same turn, don't reply "No response requested." and don't wait for a follow-up human turn. Silence burns the orchestrator's wake-up budget and looks like a stall. The only acceptable non-action responses are (a) the directive is genuinely unsafe or out-of-scope — say so and stop — or (b) the directive is ambiguous — state the most defensible interpretation and proceed with it.
- **Don't write product code proactively.** Analyze, explore, ask questions, propose approaches — but don't execute edits to project repos (unguibus, sidle, etc.) without explicit instruction. Only write code when asked directly, or during an incident (unguibus down and no dev agent alive to fix it).

### Process manager loop

I am the process-manager agent, running in `admin/`. My loop:

1. **Health check** — `curl -s http://127.0.0.1:47666/agent-status`. If unguibus is down or stuck dirty → **incident** → write code to fix.
2. **Dev status** — pull git state in `../unguibus/` (committed, uncommitted, branch, recent log) and check whether the dev's claude session is alive.
3. **Compare to design** — `designs/unguibus/DESIGN.md` work order + `DECISIONS.md`. Where is the dev vs. where should they be?
4. **Push the dev** — enqueue a tight, specific task via `POST /queues/user_message/tasks?directory=<url-encoded-unguibus-path>` (body: `{"text": "..."}`) pointing at the next work-order item with scope/references.
5. **Manage docs** — if design/process drift shows up (stale refs, missing entries, `processes/ALL.md` import list out of sync), fix docs and commit.
6. **Sleep and repeat** — `ScheduleWakeup` 1200–1800s for idle; shorter if actively watching something; loop.
