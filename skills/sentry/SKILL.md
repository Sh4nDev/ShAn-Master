---
name: "sentry"
description: "Use when the user asks to inspect Sentry issues or events, summarise recent production errors, or pull basic Sentry health data through the Sentry CLI. All queries are read-only, run with the `sentry` command."
metadata:
  opencode/autoinvoke: true
---


# Sentry, Read-Only

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## Getting set up

- Authentication first: if the CLI is not already authenticated, ask the user to run `sentry auth login` or set `SENTRY_AUTH_TOKEN` as an environment variable.
- Org and project usually need no specifying — the CLI auto-detects them from DSNs in `.env` files, source code, config defaults, and directory names. Pass `<org>/<project>` only when auto-detection fails or lands on the wrong target.
- Defaults are a `24h` time range, the `production` environment, and a limit of 20.
- Whenever output will be processed programmatically, add `--json`; `--json --fields` selects specific fields and keeps the output small.
- `sentry schema <resource>` is the quick way to discover API endpoints.

If the CLI is not installed, walk the user through:

1. Install it: `curl https://cli.sentry.dev/install -fsS | bash`
2. Authenticate: `sentry auth login`
3. Confirm: `sentry auth status`

Never ask the user to paste a full token into chat. They set it locally and confirm when ready.

## The core queries

Everything goes through the `sentry` CLI, which handles authentication, org/project detection, pagination, and retries. Use `--json` for machine-readable output.

### 1) List issues, most recent first

```bash
sentry issue list \
  --query "is:unresolved environment:production" \
  --period 24h \
  --limit 20 \
  --json --fields shortId,title,priority,level,status
```

When auto-detection cannot resolve the org/project, pass them explicitly:

```bash
sentry issue list {your-org}/{your-project} \
  --query "is:unresolved environment:production" \
  --period 24h \
  --limit 20 \
  --json
```

### 2) From a short ID to the issue

```bash
sentry issue view {ABC-123} --json
```

Use the short ID form (`ABC-123`), not the numeric ID.

### 3) Issue detail, human-readable

```bash
sentry issue view {ABC-123}
```

### 4) Events for an issue

```bash
sentry issue events {ABC-123} --limit 20 --json
```

### 5) One event in detail

```bash
sentry event view {your-org}/{your-project}/{event_id} --json
```

### 6) AI root-cause analysis

```bash
sentry issue explain {ABC-123}
```

### 7) AI fix plan

```bash
sentry issue plan {ABC-123}
```

## Reaching endpoints the CLI does not wrap

`sentry api` covers the rest:

```bash
sentry api /api/0/organizations/{your-org}/ --method GET
```

And `sentry schema` discovers what exists:

```bash
sentry schema issues
```

## Inputs and their defaults

- `org_slug`, `project_slug` — auto-detected from DSNs, environment variables, and directory names; override with a positional `{your-org}/{your-project}` when detection fails.
- `time_range` — defaults to `24h`, passed as `--period 24h`.
- `environment` — defaults to `prod`, passed inside `--query`, for example `environment:production`.
- `limit` — defaults to 20, passed as `--limit`.
- `search_query` — the optional `--query` parameter, in Sentry search syntax (`is:unresolved`, `assigned:me`).
- `issue_short_id` — used directly with `sentry issue view`.

## How to present results

- Issue lists show title, short_id, status, first_seen, last_seen, count, environments, and top_tags, ordered by most recent.
- Event details include culprit, timestamp, environment, release, and url.
- No results means saying so explicitly.
- Redact PII — emails, IPs — and never print raw stack traces.
- Auth tokens are never echoed.

## Golden test inputs

- Org: `{your-org}`
- Project: `{your-project}`
- Issue short ID: `{ABC-123}`

Example prompt: "List the top 10 open issues for prod in the last 24h."
Expected: an ordered list with titles, short IDs, counts, and last seen.
