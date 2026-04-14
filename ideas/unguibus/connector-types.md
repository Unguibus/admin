# First-class connector types

**Status:** sketch

Today every connector is a `run`-style entry: a shell command, an interval, and SHA-based change detection on stdout. It works, but common patterns (polling an HTTP endpoint, querying GitHub) collapse into boilerplate the user writes over and over. First-class connector types would bake the common shapes in.

## Why this might matter

- A `fetch` connector that just says "GET this URL" is 1 line of config; today it's `curl -sS <url>` plus worrying about exit codes, retries, auth headers, and `jq` transforms.
- A `gh` connector that says "list PRs on this repo" is a natural fit for `run: gh pr list --repo X --json …`, but the user has to know the flags, re-type the auth context, and parse the output every time. Baking `gh` in means the connector knows how to format the output as events.
- Typed connectors can expose structured config (URL, method, headers, interval, auth-env-var) instead of a shell command — easier to validate, easier to template in an integration manifest (see `integrations.md`), easier to surface errors that point at the right field.
- Opens a path for the `/connectors` read-only endpoint to show richer status per type (last HTTP status code for `fetch`, rate-limit remaining for `gh`).

## What it might look like

Each connector entry gets a `type` (default `run` for backcompat):

```toml
[[connectors]]
type = "run"                                     # existing, default
name = "disk-usage"
command = "df -h /"
interval = "5m"
event_type = "host.disk.usage"

[[connectors]]
type = "fetch"                                   # new
name = "weather"
url = "https://api.weather.example/current?lat=37&lon=-122"
method = "GET"                                   # default
headers = { "Authorization" = "Bearer ${env.WEATHER_TOKEN}" }
interval = "15m"
event_type = "weather.current"
# body -> event.data; non-2xx -> service.unguibus.connector-failed.<name>

[[connectors]]
type = "gh"                                      # new
name = "unguibus-prs"
repo = "Unguibus/unguibus"
query = "pr-list"                                # or "issues", "releases", "commits", etc.
interval = "2m"
event_type = "github.pr"
# output rows -> one event per row, id derived from pr.number
```

### `fetch` specifics

- Inputs: `url` (required), `method` (default `GET`), `headers`, `body`, `query` (params), `timeout`, `auth` block.
- Output: response body becomes `event.data` (JSON if `Content-Type: application/json`, otherwise a `{ "body": "...", "contentType": "..." }` envelope).
- Change detection: SHA of response body (same as `run`), or ETag/Last-Modified if the server supports it.
- Failure: non-2xx responses count as failures and feed the existing connector backoff; 4xx and 5xx surface as `service.unguibus.connector-failed.<name>` with the status code in the event data.

### `gh` specifics

- Wraps the `gh` CLI (already authenticated on the host — unguibus doesn't manage credentials).
- Pre-canned queries: `pr-list`, `issue-list`, `commit-list`, `release-list`, `check-runs`, etc. Each maps to a specific `gh ... --json …` invocation with a known column set.
- Output: each row becomes its own event (e.g. one event per PR, per commit). Event id derives from a natural key (PR number, commit SHA, issue number) so re-polls don't duplicate.
- Rate-limit awareness: read the `X-RateLimit-Remaining` header (via `gh api` where applicable); if remaining < threshold, back off automatically without counting as a failure.
- Fallback: if a user needs something outside the pre-canned set, they can still use a `run` connector with `gh …` directly. The typed version is for the common cases.

## Open questions

- **Type extensibility.** Are types a closed set that the server ships, or is there a plugin mechanism (this edges into integration territory — see `integrations.md`)? Starting closed and opening later is the safer bet.
- **Change-detection contracts per type.** `run` SHAs stdout. `fetch` could SHA body or use ETag. `gh` emits one event per row and dedupes on natural key. Three different contracts — document clearly or unify?
- **Auth surface.** `fetch` needs a way to pull tokens from env without letting config accidentally leak them into events. `gh` inherits the user's `gh auth` state. Integrations (per `integrations.md`) would want a single place to declare `github.token_env` once and have both `gh`-type connectors and future `run`-type commands inherit it.
- **Error shape.** Should typed connectors emit richer failure events than generic `run` failures? e.g. `service.unguibus.fetch-failed.<name>` with status code, or just reuse the existing `connector-failed` shape?
- **Naming collision.** `gh` is a specific vendor (GitHub). Once we have `gh`, users will ask for `gitlab`, `bitbucket`, `jira`, `slack`. Where's the line between "first-class connector type" and "integration that ships a typed connector"? Probably the latter wins for vendor-specific — keep first-class types to generic shapes (`fetch`, `run`, maybe `sql`, `file-watch`) and push vendor bindings into integrations.
- **Scope check.** Typed connectors are still event-driven execution — in scope. Vendor-specific ones risk pulling unguibus into "a GitHub integration" territory it shouldn't own.

## Related
- `designs/unguibus/DESIGN.md` §Components/Connectors — current `run`-only connector model
- `ideas/unguibus/integrations.md` — integration bundles are probably the right home for vendor-specific typed connectors; first-class types stay generic
- `ideas/unguibus/delivery-actions.md` — connector types on the ingress side mirror action types on the egress side; the primitive shapes might unify
