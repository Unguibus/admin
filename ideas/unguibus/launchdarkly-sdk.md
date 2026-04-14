# LaunchDarkly SDKs in unguibus (flags + log collection)

**Status:** sketch

Adopt LaunchDarkly's SDKs across both unguibus packages — Node client-side SDK in `@unguibus/server`, Electron SDK in `@unguibus/console` — for two purposes: feature flagging (gate risky behavior, dark-launch new components) and log collection (the new LD enterprise feature that captures logs alongside flag evaluations for correlated debugging).

## Why this might matter

- **Flagging risky subsystems.** The Phase 1 components flagged as required (agent loop, watchdog, MCP server, install flow) are each a potential source of regressions. A kill switch on "spawn `claude --resume` via new path" or "run watchdog" lets us ship aggressively and yank server-side without a release.
- **Gradual rollout.** When `integrations` / `plugins` / typed connectors land, flag-gated rollout gives us a way to dark-launch them per user before they become load-bearing.
- **Correlated log collection.** LD's log-collection feature attaches logs to the flag-evaluation context, so when a flag flip causes a regression we see the log burst next to the evaluation event. For a system with agent loops, connectors, and hooks fanning out across processes, that correlation is where debugging time actually goes.
- **Two SDKs because two runtimes.** Server is Bun/Node-shaped (client-side Node SDK). Console is Electron (Electron SDK, which handles the renderer/main split correctly). Sharing context keys between them means we can tell "server X and console Y are the same user" at analysis time.

## What it might look like

### In `@unguibus/server`

- Wire the LD client-side Node SDK at server startup with an environment-derived context (user id = `os.userInfo().username`, host = `os.hostname()`, version = package.json).
- Expose flag reads through a thin internal module so callers don't import the SDK directly — makes SDK swaps (or fallback to "flag default" in air-gapped installs) a one-file change.
- Initial flags to gate: `agent-loop-v2`, `watchdog-active`, `install-flow`, `mcp-server-enabled`. Each defaults to on in prod, off during canary.
- Log collection: pipe the server's structured log stream into LD's log collector, tagged with the current flag context.

### In `@unguibus/console`

- LaunchDarkly Electron SDK initialized in the main process; renderer reads flags via an IPC bridge the SDK already provides.
- Context shares the user id/host with the server so a single LD user sees both halves.
- Initial flags to gate: new console views (`/queues`, `/connectors`, `/subscriptions`, `/agent-status`) as they land — lets us ship views behind flags even if their backing endpoints aren't stable yet.
- Log collection for renderer-side errors and main-process lifecycle events.

### Shared concerns

- **Offline / air-gapped behavior.** LD SDKs ship with a local fallback. Document the default for every flag so an unguibus install with no internet still behaves sensibly.
- **Secret management.** LD environment SDK keys are client-side (not secret per se — the client-side SDKs are designed to ship the key to end users), but we still don't want them embedded in the open-source repo. Use env-var injection at build time.
- **Opt-out.** A user who doesn't want telemetry should be able to disable LD entirely via a config switch. "Phone home" defaults need to be explicit in the README.

## Open questions

- **Scope fit.** unguibus scope is event-driven execution. Adding a dependency on a specific vendor's flag/telemetry SDK isn't execution — it's operational tooling. Counter: every shipping product needs *some* flag/telemetry layer, and picking one deliberately beats retrofitting three.
- **Vendor coupling.** LD SDKs are not swap-in-swap-out for OpenFeature (though OpenFeature has an LD provider). Do we code against OpenFeature's interface and plug LD behind it, to keep future flexibility? Adds a layer; may be worth it.
- **Project freedom.** Individual users running unguibus locally shouldn't need an LD account. The SDK has to degrade gracefully for local dev — all flags return their default, no telemetry attempted.
- **Log collection consent.** Log collection is a new LD enterprise feature; users in the field need to know what leaves their machine. Needs a user-facing disclosure and a default (probably off-by-default in open source, on for internal-org builds).
- **Relationship to a hypothetical `launchdarkly` *plugin*.** Distinct directions: *this* idea is unguibus consuming LD for its own telemetry. A `launchdarkly` plugin (see `plugins.md`) would expose LD *to* unguibus users as connectors/actions. Both could coexist; they don't share code.
- **Logging shape.** If we ship LD log collection, do we also keep the local log file? Pick one as source of truth; the other is a mirror.

## Related
- `designs/unguibus/DESIGN.md` §Packages — two-package structure (`@unguibus/server`, `@unguibus/console`); this idea touches both
- `designs/unguibus/DESIGN.md` §Components/Agent Loop, §Watchdog, §MCP Server, §CLI — candidate flag-gate targets (the Phase 1 required-but-risky list)
- `ideas/unguibus/plugins.md` — mentions a user-facing `launchdarkly` plugin; unrelated to this idea (consumption vs. exposure)
