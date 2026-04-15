# Registered Directories

**Status:** Draft  
**Applies to:** unguibus v0.1+  
**Supersedes:** —

---

The key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY in this document are to be interpreted as described in RFC 2119 and RFC 8174.

---

## Overview

Registered directories allow project repos to carry their own subscription config in a local `.unguibus.toml` file. Registering a directory causes unguibus to read and apply that local config, so the project controls its own event routing without requiring operator edits to the global `config.toml`.

## Global config

`[[registered]]` entries in `config.toml`:

```toml
[[registered]]
directory = "/absolute/path/to/project"
```

`directory` MUST be a non-empty absolute path. The server MUST normalize it (symlinks resolved, trailing slash removed) before storage. The directory need not exist on disk at config load time (the user may register before cloning); however, local config (`.unguibus.toml`) is only read when the directory exists.

## Local config (`.unguibus.toml`)

A `.unguibus.toml` file at the root of a registered directory declares subscriptions without a `directory` field — the directory is implicit.

```toml
[[subscriptions]]
pattern = "service.github.pr-updated.myorg.*.*"

[[subscriptions]]
pattern = "service.slack.message-posted.my-team"
prompt = "A message was posted. Check if action is needed."
```

The pattern grammar MUST be the same as global `[[subscriptions]]` patterns (see `specs/unguibus/events.md`). `prompt` is optional.

The server MUST re-read `.unguibus.toml` on each config hot-reload (alongside `config.toml`). If `.unguibus.toml` is absent or unparseable, the directory is still registered but contributes no local subscriptions; the server SHOULD log a warning for a parse failure.

## Subscription resolution

When resolving effective subscriptions for a directory, the server MUST merge:
1. Global `[[subscriptions]]` entries whose `directory` matches the cwd.
2. Local subscriptions from `.unguibus.toml` for any matching `[[registered]]` entry.

Effective subscriptions = union of both. Duplicates (same pattern from both sources) are deduplicated.

## Persistence

The server MUST maintain a `registered_directories` table. Rows MUST be created when a `[[registered]]` entry is loaded. Rows MUST be removed when the entry is removed from config and the directory has no undelivered tasks and no active pid.

## REST endpoint

`GET /registered` MUST return the list of registered directories with their status:

```json
{
  "registered": [
    {
      "directory": "/absolute/path",
      "exists": <bool>,
      "localConfigPresent": <bool>,
      "localSubscriptions": [{"pattern": "<string>", "prompt": "<string>?"}]
    }
  ]
}
```

## CLI

`unguibus register [<directory>]` — see `specs/unguibus/cli.md`.
