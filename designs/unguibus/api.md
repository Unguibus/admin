# API (Actions, REST, MCP, CLI)

## Action layer

The REST API, MCP server, and CLI are three parallel entry points into a single internal service layer. The actual logic lives in the service layer; the entry points are thin wrappers that translate protocol-level requests into action calls and action results into protocol-level responses. No action goes through MCP to reach REST or vice versa.

All actions are single-item — no batch variants. Clients that need batch semantics loop at the call site. This keeps the action surface minimal and avoids batch-vs-single-item ambiguity across entry points.

## REST API

HTTP/1.1 on `127.0.0.1:47666` (loopback-only, no authentication). The REST API is the canonical wire format: the CLI wraps it and the console polls it. MCP tools make their own HTTP calls.

**Directory as query parameter (R7 #9).** Endpoints that target a cwd take `?directory=<absolute-path>` as a query parameter rather than a URL-encoded path segment. The reason: `%2F` in path segments is handled inconsistently by proxies, load-balancers, and standard-library URL parsers — many decode it back to `/` before routing. Query strings avoid this entirely and are easier to construct at the terminal. `directory` is always absolute and normalized on receipt.

**Idempotent publish.** `POST /events` with a caller-supplied `id` is idempotent: re-publishing returns the original event (200) rather than creating a duplicate (201). This makes `id` a reliable deduplication key for publishers that may retry on network errors.

**Introspection endpoints.** `/queues`, `/connectors`, `/subscriptions`, `/agent-status` are strictly read-only endpoints that expose cached server state for the console. They live on the same port as the mutation endpoints — the console is a local-only consumer inside the same trust boundary.

## MCP Server

A stdio-based MCP server that translates tool calls into HTTP requests to the running unguibus server. Registered via `claude mcp add unguibus -- <binary> mcp`, runs as a Bun script.

MCP is the only path by which a Claude Code session can publish events, query the log, or manage tasks without leaving the Claude interface. Without MCP, agents participate in unguibus only as passive recipients of hook-delivered events — the chained-pipeline model (agent publishes event → other agent reacts) is impossible.

Tool names map 1:1 to actions. Subscriptions are config-only; there is no `subscribe`/`unsubscribe` tool. The MCP script reads `config.toml` at startup to find the server port, respecting `UNGUIBUS_HOME`.

## CLI

A compiled single-file `unguibus` binary (`bun build --compile`). All commands proxy to the REST API; the CLI reads `config.toml` to find the port.

The CLI is the human admin surface: publishing events, querying the log, managing tasks, running `unguibus install`. It omits `claim` and the hook endpoints — those are programmatic delivery paths, not human admin surface.

`--json` on all commands switches to machine-readable output for scripting and `jq` pipelines.

## Entry-point parity

All three entry points (REST, MCP, CLI) expose the same action set. Adding a new action means updating all three; the shared service layer is the single place where action logic lives. This is enforced by convention, not by the type system — the implementer is responsible for keeping entry points in sync when the action layer changes.
