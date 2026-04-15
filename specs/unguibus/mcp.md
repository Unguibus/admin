# MCP Server

**Status:** Draft  
**Applies to:** unguibus v0.1+  
**Supersedes:** —

---

The key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY in this document are to be interpreted as described in RFC 2119 and RFC 8174.

---

## Overview

The MCP server is a stdio-based MCP server that translates tool calls into HTTP requests to the running unguibus REST API. It MUST be registerable via:

```
claude mcp add unguibus -- <binary> mcp
```

`unguibus install` MUST perform this registration automatically.

## Server discovery

The MCP script MUST read `config.toml` at startup to find `port`, respecting `UNGUIBUS_HOME` for the config location. It MUST target `http://127.0.0.1:<port>`.

## Tools

The MCP server MUST expose exactly the following tools:

| Tool name | Maps to |
|-----------|---------|
| `publish_event` | `POST /events` |
| `query_events` | `GET /events` |
| `get_pending_events` | `GET /events/pending` |
| `claim_pending_events` | `POST /events/pending/claim` |
| `enqueue_task` | `POST /queues/:queueName/tasks` |
| `list_tasks` | `GET /tasks` or `GET /queues/:queueName/tasks` |
| `cancel_task` | `DELETE /tasks/:id` |
| `send_user_message` | `enqueue_task` on queue `user_message` (sugar) |

There MUST NOT be `subscribe`, `unsubscribe`, or `list_subscriptions` tools — subscriptions are config-only.

Each tool's parameter schema and description MUST mirror the corresponding REST endpoint's request parameters (same names, same types, same semantics).

## Error handling

If the unguibus server is unreachable, tool calls MUST return a structured error:
```json
{"error": "unguibus_unreachable", "message": "unguibus server unreachable at 127.0.0.1:<port> — run the 'unguibus' service or check its status"}
```

HTTP 4xx/5xx responses from the server MUST be surfaced as tool errors with the server's `message` field forwarded to the MCP caller.
