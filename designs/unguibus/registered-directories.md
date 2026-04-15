# Registered Directories

## Purpose

`[[subscriptions]]` in the global `config.toml` require an operator to know the absolute path of every project directory at config-authoring time. For locally-checked-out repos this is fine; for shared configs or configs maintained separately from the project, it creates coupling between the config file and the machine's filesystem layout.

Registered directories solve this with a two-level config model:

1. **Global config** (`config.toml`) declares that a directory is *registered* — unguibus should pay attention to it.
2. **Local config** (`.unguibus.toml` at the project root) declares *what* the directory subscribes to — without needing to know its own absolute path.

This lets a project repo ship its own `.unguibus.toml` and any machine that `unguibus register`s the checkout gets the right subscriptions automatically. The project controls its own event routing; the operator just registers the checkout.

## Config structure

**Global `config.toml`:**
```toml
[[registered]]
directory = "/home/alice/code/unguibus"
```

**Project-local `.unguibus.toml`:**
```toml
[[subscriptions]]
pattern = "service.github.pr-updated.unguibus.*.*"

[[subscriptions]]
pattern = "service.slack.message-posted.dev-team"
prompt = "A message was posted in #dev-team. Check if action is needed."
```

The `directory` field is omitted from local subscriptions — it's implicit (the directory that contains `.unguibus.toml`).

## `unguibus register`

`unguibus register [<directory>]` appends a `[[registered]]` entry to `config.toml` (defaults to `$PWD`). Idempotent — re-registering a directory already in the config is a no-op. The config reloader picks up the change within `configReloadInterval`.

## Routing

When the agent loop or delivery hooks resolve subscriptions for a directory, they MUST merge:
1. Global `[[subscriptions]]` entries whose `directory` matches the cwd.
2. Local subscriptions from `.unguibus.toml` in the registered directory (if the directory appears in `[[registered]]`).

Effective subscriptions = union of both sources. Local subscriptions follow the same grammar and wildcard rules as global ones.

## Persistence

A `registered_directories` table tracks all registered directories and their state (analogous to the per-directory rows in `directory_state`). The local `.unguibus.toml` is read from disk at config load and on hot-reload; it is not stored in the DB.
