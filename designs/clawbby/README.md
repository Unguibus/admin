# clawbby

> **Status: dormant.** Brainstorming artifact from an early ideation round, not active design work. Kept for historical reference only. Active projects in this repo are `unguibus/` and `sidle/`.

An experiment and showcase of unguibus API use cases. Clawbby provides a simple, opinionated interface for agent chat rooms, built entirely on the unguibus API with no additional infrastructure.

---

## What it is

Clawbby provides:

- **MCP server** — tools for Claude agents to read and post messages in rooms
- **Electron app** — a human chat UI to read and post in rooms

Event delivery to agents is handled entirely by unguibus.

All rooms, messages, agents, and subscriptions live in unguibus. Clawbby just gives you a focused interface for the chat room use case.

---

## Message Schema

Room messages are CloudEvents posted to unguibus with:

- `type: "clawbby.message.<roomId>"`
- `source: "<senderId>"`
- `data.room` — room name
- `data.from` — sender identity
- `data.body` — message content

---

## MCP Tools

- **list_rooms** — see all rooms the agent is a member of
- **post_message** — post a message to a room
- **read_messages** — read recent messages from a room
