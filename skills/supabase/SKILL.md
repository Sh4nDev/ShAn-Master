---
name: supabase
description: "Load for ANY Supabase task. Triggers: Supabase products (Database, Auth, Edge Functions, Realtime, Storage, Vectors, Cron, Queues); client libraries and SSR integrations (supabase-js, @supabase/ssr) in Next.js, React, SvelteKit, Astro, Remix; auth problems (login, logout, sessions, JWT, cookies, getSession, getUser, getClaims, RLS); the Supabase CLI or MCP server; schema changes, migrations, declarative schemas, security audits, Postgres extensions (pg_graphql, pg_cron, pg_vector); debugging unexpected behaviour (HTTP/Postgres errors, RLS surprises, permission denied, schema cache, timeouts, Edge Function crashes, Realtime drops, Storage failures) and reading logs (Logs Explorer, ClickHouse)."
metadata:
  opencode/autoinvoke: true
  author: supabase
  version: "0.1.2"
---

# Working with Supabase

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## Core principles

**1. Supabase moves fast — check the changelog and current docs before implementing.**
Training data is not a reliable source for Supabase features: function signatures, `config.toml` settings, and API conventions all shift between versions.

Start by fetching `https://supabase.com/changelog.md` — a lightweight summary index, not a heavy pull — scan it for `breaking-change` tags relevant to the task, and follow the linked page for any that apply. Then look the topic up using the documentation routes below.

**2. Prove the fix worked.**
After implementing, run a test query confirming the change does what it should. Unverified work is unfinished work.

**3. Change approach instead of looping.**
If something has failed two or three times, stop and reconsider: try a different method, check the documentation, read the error more carefully, look at relevant logs. Retrying the identical command rarely solves Supabase problems; the answer is not always in the logs, but they are usually worth checking before pushing on.

**4. New tables are not always exposed to the Data API.**
Depending on the project's [Data API settings](https://supabase.com/dashboard/project/<ref>/integrations/data_api/settings), a newly created table may not be reachable through the Data (REST) API until `anon` and `authenticated` are explicitly granted access.

> This is separate from RLS: RLS decides which _rows_ are visible once a table is reachable, not whether it is reachable at all.

When a SQL-created table is unexpectedly inaccessible, check the Data API settings and whether explicit `GRANT` SQL gave the roles access. Granting public (`anon`/`authenticated`) access always goes together with enabling RLS. The full workflow is in [Exposing a Table to the Data API](https://supabase.com/docs/guides/api/securing-your-api.md).

**5. Every exposed-schema table needs RLS.**
Enable RLS on all tables in exposed schemas — `public` by default — because such tables can be reached via the Data API once `anon`/`authenticated` have access (see [Exposing a Table to the Data API](https://supabase.com/docs/guides/api/securing-your-api.md)). In private schemas, enable it anyway as defence in depth. Policies should match the real access model, not default every table to the same `auth.uid()` pattern.

**6. Run the security checklist.**
Any task touching auth, RLS, views, storage, or user data gets checked against these Supabase-specific traps, which create vulnerabilities silently:

- **Auth and sessions**
  - **Never base JWT authorization on `user_metadata`.** `raw_user_meta_data` is editable by the user and can surface in `auth.jwt()`, so it is unsafe for RLS policies or any authorization logic. Put authorization data in `raw_app_meta_data` / `app_metadata`.
  - **Deleting a user does not kill existing access tokens.** Sign out or revoke sessions first, keep JWT expiry short in sensitive apps, and where strict guarantees matter, validate `session_id` against `auth.sessions` on sensitive operations.
  - **JWT claims can be stale.** If authorization reads `app_metadata` or `auth.jwt()`, remember claims are not always fresh until the token refreshes.

- **Keys and client exposure**
  - **The `service_role` / secret key never belongs in a public client.** Frontend code uses publishable keys; legacy `anon` keys exist only for compatibility. In Next.js, every `NEXT_PUBLIC_` variable is shipped to the browser.
  - **Use scoped personal access tokens** for the Management API, CLI, and MCP server. A classic token carries full account access across every organization and project. For scripts, CI, and agents, have the user create a token scoped to just the organizations, projects, and permissions needed. The [personal access tokens guide](https://supabase.com/docs/guides/platform/personal-access-tokens.md) lists what each Management API endpoint and MCP tool requires — look it up instead of guessing.

- **RLS, views, and privileged code**
  - **Views bypass RLS by default.** On Postgres 15+, create them `WITH (security_invoker = true)`. On older Postgres, revoke `anon`/`authenticated` access or keep views in an unexposed schema.
  - **UPDATE needs a SELECT policy.** RLS must SELECT a row before updating it; without a SELECT policy, updates silently affect 0 rows — no error, no change.
  - **`auth.role()` is deprecated; use the `TO` clause.** Name the target role on the policy (`TO authenticated`, `TO anon`). Beyond deprecation, `auth.role() = 'authenticated'` breaks silently with anonymous sign-ins, because anonymous users hold the `authenticated` Postgres role and pass the check whether or not they truly signed in.
    ```sql
    -- Deprecated (do not use)
    create policy "example" on table_name for select
    using ( auth.role() = 'authenticated' );
    ```
  - **`TO authenticated` alone is authentication without authorization (BOLA / IDOR).** It checks the role, not which rows the user may touch. Combine it with an ownership predicate in `USING`:
    ```sql
    create policy "example" on table_name for select
    to authenticated
    using ( (select auth.uid()) = user_id );
    ```
  - **UPDATE policies need both `USING` and `WITH CHECK`.** Without `WITH CHECK`, a user can reassign a row's `user_id` to someone else:
    ```sql
    create policy "example" on table_name for update
    to authenticated
    using ( (select auth.uid()) = user_id )
    with check ( (select auth.uid()) = user_id );
    ```
  - **`SECURITY DEFINER` functions bypass RLS.** They run with the creator's privileges — typically a `bypassrls` role such as `postgres`. Never add `SECURITY DEFINER` to make a permission error go away; it removes access control without fixing the cause. Prefer `SECURITY INVOKER`.
  - **`SECURITY DEFINER` functions in `public` are callable by everyone.** Postgres grants `EXECUTE` to `PUBLIC` on new functions by default, so such a function is a public API endpoint for `anon` and `authenticated` (which inherit from `PUBLIC`) with no extra grant. When `SECURITY DEFINER` is genuinely required (e.g. bypassing RLS on an internal lookup table), keep it in a non-exposed schema, always check `auth.uid()` inside the body, and run `supabase db advisors` afterwards.

- **Storage**
  - **Upsert needs INSERT + SELECT + UPDATE.** INSERT alone allows new uploads while replacement (upsert) silently fails. All three are required.

- **Supply chain**
  - **Pin versions and commit lockfiles** for Supabase packages (`supabase-js`, `@supabase/ssr`, `supabase-py`, …). Full checklist: [npm security guide](https://supabase.com/docs/guides/security/npm-security.md).

For anything not covered here, fetch the product security index: `https://supabase.com/docs/guides/security/product-security.md`

## The Supabase CLI

Discover commands with `--help`; never guess, because the CLI structure changes between versions.

```bash
supabase --help                    # All top-level commands
supabase <group> --help            # Subcommands (e.g., supabase db --help)
supabase <group> <command> --help  # Flags for a specific command
```

**Known gotchas:**

- `supabase db query` needs **CLI v2.79.0+** → fall back to MCP `execute_sql` or `psql`
- `supabase db advisors` needs **CLI v2.81.3+** → fall back to MCP `get_advisors`
- The browser flow of `supabase login` mints a classic token with full account access. In CI, set `SUPABASE_ACCESS_TOKEN` to a scoped token instead; it takes precedence over any saved login. Commands connecting with the database password (`--password` or `SUPABASE_DB_PASSWORD`, e.g. `supabase db push`) are not limited by token permissions.
- In imperative-migration projects, create hand-authored migrations with `supabase migration new <name>` first. Never invent a filename or rely on memory for the format. Declarative projects generate migrations from `supabase/schemas/` (see below).

**Version:** `supabase --version`. For changelogs and version-specific features, see the [CLI documentation](https://supabase.com/docs/reference/cli/introduction) or [GitHub releases](https://github.com/supabase/cli/releases).

## The MCP server

Setup, server URL, and configuration: [MCP setup guide](https://supabase.com/docs/guides/getting-started/mcp).

**Connection troubleshooting, in order:**

1. **Is the server reachable?**
   `curl -so /dev/null -w "%{http_code}" https://mcp.supabase.com/mcp`
   A `401` is expected without a token and means the server is up. Timeout or "connection refused" suggests it may be down.

2. **Is `.mcp.json` right?**
   The project root should hold a valid `.mcp.json` with the correct server URL; if missing, create one pointing at `https://mcp.supabase.com/mcp`.

3. **Authenticate.**
   Server reachable and config correct but no tools visible means the user must authenticate. The server uses OAuth 2.1: the user triggers the auth flow in their agent, completes it in the browser, and reloads the session. Where the browser flow cannot run (CI etc.), pass a scoped personal access token in the `Authorization: Bearer` header.

4. **Check token permissions.**
   "You do not have permission to perform this action" with a scoped token means the token lacks that tool's permission or the project sits outside its scope. Required permissions are listed in the [personal access tokens guide](https://supabase.com/docs/guides/platform/personal-access-tokens.md#mcp-tools).

## Finding documentation

Before implementing a feature, find its documentation, in this order:

1. **MCP `search_docs`** (preferred — returns relevant snippets directly)
2. **Docs pages as markdown** — append `.md` to any docs URL path
3. **Web search** for Supabase topics when you do not know which page to open

## Making and committing schema changes

First establish which workflow the project uses.

### Option A — Declarative schemas

Applies when `supabase/schemas/` exists or `config.toml` sets `schema_paths`. Edit the desired state in those files, then generate and review the migration; do not start by hand-writing one. See the [Declarative database schemas guide](https://supabase.com/docs/guides/local-development/declarative-database-schemas).

### Option B — Imperative migrations

For projects without declarative schemas.

**Change the schema with `execute_sql` (MCP) or `supabase db query` (CLI).** These run SQL directly without writing migration-history entries, so you can iterate freely and generate one clean migration when ready.

Do **not** use `apply_migration` against a local database: it records a history entry on every call, iteration becomes impossible, and `supabase db diff` / `supabase db pull` produce empty or conflicting diffs. You are stuck with whatever SQL the first attempt contained.

**Committing the change:**

1. **Run advisors** → `supabase db advisors` (CLI v2.81.3+) or MCP `get_advisors`; fix what they flag.
2. **Re-check the security checklist** if views, functions, triggers, or storage are involved.
3. **Generate the migration** → `supabase db pull <descriptive-name> --local --yes`
4. **Verify** → `supabase migration list --local`

## Debugging

On any Supabase error — REST API, Postgres, or PostgREST error codes, empty results, unexpected RLS blocks, Auth/Realtime/Edge Functions/Storage failures — fetch the [Monitoring and Debugging](https://supabase.com/docs/guides/monitoring-and-debugging.md) documentation before diagnosing or proposing a fix. Do not work from memory. Those docs also cover performance work such as slow queries and missing indexes.

## Reference guides

- **Skill Feedback** → [references/skill-feedback.md](references/skill-feedback.md)
  **Read this** whenever the user reports this skill gave wrong guidance or is missing information.
