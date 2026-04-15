# unguibus specs

Normative specifications for [unguibus](https://github.com/Unguibus/unguibus).

**Status: not yet written.** The design doc ([`designs/unguibus/DESIGN.md`](../../designs/unguibus/DESIGN.md)) currently contains spec-level detail (exact REST routes, validation rules, schema definitions, algorithm steps) mixed with design rationale. That content needs to be extracted into MUST/SHOULD/MAY spec documents here, and the design trimmed to architecture and intent.

---

## Expected spec files

Once extracted from the design, specs should cover:

- **`events.md`** — CloudEvents 1.0 conformance, event schema fields, reserved `service.unguibus.*` namespace, validation rules
- **`rest-api.md`** — all REST endpoints: verbs, routes, request/response shapes, status codes, error formats
- **`agent-loop.md`** — dirty-flag semantics, adaptive backoff, spawn behavior (`claude --continue` + new-session fallback), watchdog (`warnAfter`/`killAfter`), directory takeover
- **`connectors.md`** — SHA-based dedup, per-connector timeout, exit-code backoff rules
- **`hooks.md`** — the 7 Claude hook entries, what each publishes, startup verification behavior (exit code 2 on missing hooks)
- **`config.md`** — `config.toml` schema, `[[subscriptions]]` grammar, validation rules (`warnAfter < killAfter`, hot-reload interval)
- **`persistence.md`** — SQLite schema, watermark semantics, task queue (`directory_tasks`) contract
- **`mcp.md`** — MCP server tools: names, inputs, outputs, error conditions

---

## When to write these

Write a spec when:
- You're about to implement a component and need a stable contract to test against.
- The design for a component is settled and you want to lock the normative surface before coding.

Start with whichever component the dev is currently implementing. `rest-api.md` and `agent-loop.md` cover the most actively-exercised surface and are the highest priority.
