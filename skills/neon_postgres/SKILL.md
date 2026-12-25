---
name: neon-postgres
description: >-
  Working with Lakebase Postgres on Neon: connections and the pooled-versus-direct
  choice, schema migrations, branching, autoscaling, scale-to-zero, instant
  restore, read replicas, IP allow lists, logical replication, and Lakebase
  Search. Use when the work centres on an existing DATABASE_URL, SQL, schema,
  inspection, or search. New backends, Auth, files, Functions, and LLM calls
  belong to the parent `neon` skill; live queries, reactive UIs, and realtime
  data belong to `neon-realtime`. Also use for "@neondatabase/serverless",
  "@neondatabase/neon-js", "neon inspect db", "semantic search", "vector
  search", "full-text search", "BM25", or "hybrid search".
metadata:
  opencode/autoinvoke: true
  parent: neon
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

**Start with the parent skill.** The `neon` skill covers the Neon overview, getting started, and general development practice. If it is not installed, fetch it from https://neon.com/docs/ai/skills/neon/SKILL.md or install it with:

```bash
neon skills -s neon -y
```

# Lakebase Postgres on Neon

Lakebase Postgres is the database at Neon's core. Its architecture runs OLTP directly on cloud object storage, separating storage from compute — which is what makes autoscaling, branching, instant restore, and scale-to-zero possible. It is fully Postgres-compatible, so any language, framework, or ORM that speaks Postgres works with it.

Whether you reach it through Neon or through Databricks it is the same database; this skill covers the Neon route.

Neighbouring concerns live elsewhere: login, users, sessions, and `@neondatabase/auth` in `neon-auth`; live queries, reactive UIs, and realtime data in `neon-realtime`.

## Setting up

### 1. Organisation and project

If a `DATABASE_URL` is already available — from the prompt, the environment, or the repo — or a `.neon` file already points at a project, use that. Do not list organisations or create a second project just to do schema work.

Otherwise, list organisations and projects through the CLI (the default) or the MCP server, and let the user pick an existing project or create a new one.

### 2. The connection string

An already-supplied `DATABASE_URL` is the one to use; do not fetch another through the CLI or MCP.

Otherwise obtain it via the CLI (default), `neon env pull`, or the MCP server, and store it in `.env` as `DATABASE_URL`. Read that file before modifying it so existing values are not overwritten.

#### Pooled or direct?

| Workload                                 | Connection       |
| ---------------------------------------- | ---------------- |
| Web applications, serverless functions   | Pooled (-pooler) |
| Schema migrations                        | Direct           |
| pg_dump / pg_restore                     | Direct           |
| Logical replication                      | Direct           |
| Long-running analytics with temp tables  | Direct           |
| Admin tasks needing SET or session state | Direct           |
| LISTEN / NOTIFY                          | Direct           |

### 3. Driver and connection method

Keep whatever ORM and driver the project already uses. For new TypeScript schema work with no established choice, Drizzle is a reasonable suggestion: https://neon.com/docs/guides/drizzle.md. The connection-methods guide explains which driver fits how your runtime treats code: https://neon.com/docs/connect/choose-connection.md.

Driver specifics:

- **Vercel:** `node-postgres` (`npm install pg`) with Vercel Fluid compute, plus `import { attachDatabasePool } from "@vercel/functions";`
- **Cloudflare:** `node-postgres` behind Cloudflare Hyperdrive.
- **Neon Functions:** `node-postgres` — the functions are long-running and reuse the pool across requests.
- **Serverless and edge generally** (Netlify, for example): the `@neondatabase/serverless` driver — HTTP transport for one-shot queries, WebSocket when transactions are needed. https://neon.com/docs/serverless/serverless-driver.md

### 4. Schema

Manage schema and migrations as code. Ad hoc migrations run straight against the database are hard to manage afterwards. With an ORM in place, follow its practices — with Drizzle, for instance, let Drizzle own schema and migrations unless told otherwise.

## Branching

Relevant when planning isolated environments, testing schema migrations, preview deployments, or automating branch lifecycles.

- Branches are instant copy-on-write clones; no full data copy happens.
- Every branch gets its own compute endpoint.
- Create, inspect, and compare branches through the Neon CLI or MCP server.

https://neon.com/docs/introduction/branching.md

For the detailed workflows — normal versus schema-only branches, reset-from-parent, choosing CLI or MCP — use the `neon-postgres-branches` skill. If it is missing, fetch https://neon.com/docs/ai/skills/neon-postgres-branches/SKILL.md or install it:

```bash
neon skills -s neon-postgres-branches -y
```

## Migrations

Rehearse a migration on a branch of production, against production-like data, before applying it to production itself.

Run migrations over a **direct (non-pooled)** connection string. `neon connection-string` returns the direct string by default; confirm the hostname carries no `-pooler` suffix.

## Diagnostics and Neon-specific performance

Reach for Neon's predefined, read-only diagnostics before hand-writing catalog queries. The CLI's `neon inspect db` subcommands and the MCP server's `inspect_database` tool run the same checks.

This section covers Neon-specific diagnostic tooling, compute cache behaviour, and platform signals. When the evidence points at generic Postgres work — rewriting a query, choosing an index, changing a schema, reading plan nodes — load the [`postgres-best-practices`](https://github.com/neondatabase/postgres-skills/tree/main/skills/postgres-best-practices) skill and carry the diagnostic evidence into that workflow.

Reference docs:

- CLI: https://neon.com/docs/cli/inspect.md
- Query performance: https://neon.com/docs/postgresql/query-performance.md
- `pg_stat_statements`: https://neon.com/docs/extensions/pg_stat_statements.md
- Neon Local File Cache: https://neon.com/docs/extensions/neon.md

### CLI or MCP?

Prefer the CLI when terminal access and authentication are available:

```bash
neon inspect db <check>
```

The CLI resolves project and branch from the current Neon context; `--project-id`, `--branch`, and `--database-name` override that. Omitting `--database-name` inspects every database on the branch. Reserve `--db-url` for inspecting a Postgres database directly instead of resolving it through the Neon API.

Over MCP, call `inspect_database` with `projectId` and one `check`, adding `branchId`, `databaseName`, or `computeId` only when needed. Omitting `databaseName` inspects all databases on the branch. Raise `limit` only when a result reports truncation.

### Choosing the check

| Symptom or question                            | Checks                               |
| ---------------------------------------------- | ------------------------------------ |
| Which relations consume storage?               | `table-sizes`, `index-sizes`         |
| Is an index unused or a table scanned heavily? | `unused-indexes`, `seq-scans`        |
| What has run for 5+ minutes or holds locks?    | `long-running-queries`, `locks`      |
| Which queries consume the most total time?     | `outliers`                           |
| Which queries run most often?                  | `calls`                              |
| Does the active data fit in compute cache?     | `lfc-hit-rate`, `working-set`        |
| Is autovacuum behind or is space wasted?       | `vacuum-stats`, `bloat`              |
| Is logical replication healthy?                | `replication-slots`, `subscriptions` |

Three checks are easy to confuse:

- `long-running-queries` shows statements running **right now** for over five minutes.
- `outliers` ranks queries by cumulative execution time since statistics were reset — not by mean latency.
- `calls` ranks by execution count over that same statistics history.

`outliers` and `calls` need `pg_stat_statements`; `lfc-hit-rate` and `working-set` need the `neon` extension. If a check reports a missing extension, ask before running the suggested `CREATE EXTENSION` — installing an extension modifies the database.

### Reading results without fooling yourself

- `unused-indexes` produces candidates, not permission to drop. Confirm the observation window, constraints, and workload first.
- A sequential scan can be the right plan for a small table, or a query reading much of one. Check table size, selectivity, and the query plan before adding an index.
- `bloat` is a statistical estimate. Confirm the impact, and plan for locks or maintenance, before `VACUUM FULL`, `REINDEX`, or similar remediation.
- Cache and Postgres statistics reset whenever compute restarts, scale-to-zero suspension included. Run a representative workload before interpreting fresh `lfc-hit-rate`, `working-set`, `vacuum-stats`, or `pg_stat_statements` numbers.
- Compute-wide checks (`lfc-hit-rate`, `working-set`, `replication-slots`) run once even when every database is being inspected.
- One failing database can fail an all-databases inspection. Retry the check with an explicit `databaseName` to isolate it.

### Cache behaviour for a single query

Plain `EXPLAIN (ANALYZE, BUFFERS)` reports Postgres shared-buffer activity but says nothing about Neon's Local File Cache (LFC) or page prefetching. For a safe read-only query, add Neon's `FILECACHE` and `PREFETCH` options:

```sql
EXPLAIN (ANALYZE, BUFFERS, PREFETCH, FILECACHE)
SELECT ...;
```

- `File cache: hits` — pages found in the compute's LFC.
- `File cache: misses` — pages absent from the LFC, fetched from database storage.
- `Prefetch: hits`, `misses`, `expired`, and `duplicates` — how effectively Neon fetched pages ahead of the executor asking for them.

`FILECACHE` and `PREFETCH` report on this query alone and need no `neon` extension. The `lfc-hit-rate` and `working-set` inspections, by contrast, give compute-wide statistics and do require the extension.

The MCP `explain_sql_statement` tool produces a standard plan but exposes neither option. To gather those Neon-specific metrics through MCP, use `run_sql` with the explicit read-only `EXPLAIN` statement above.

`ANALYZE` executes the statement, so use it only when execution is safe — never autonomously on mutating SQL. Compare cold- and warm-cache runs carefully: the first execution can populate the cache and materially change later results.

### A performance workflow

1. Reproduce the symptom and note its time window.
2. Run the smallest relevant `inspect` checks from the table.
3. Pin down a specific query before changing schema or compute. Use MCP `explain_sql_statement` for a standard plan, or the Neon-specific `EXPLAIN` when LFC or prefetch behaviour matters.
4. If the bottleneck is query shape, indexing, schema, locking, or vacuum behaviour, load `postgres-best-practices` and bring the inspection results and query plan along. Neon compute, cache, connection, and platform decisions stay in this skill.
5. Re-run the same check and workload to verify the change.

When the user specifically needs queries ranked by average execution time with a custom threshold and limit, MCP `list_slow_queries` replaces `inspect_database`. Beyond the explicit `EXPLAIN` case above, use `run_sql` only for read-only diagnostic SQL that the predefined checks cannot answer.

## Platform features at a glance

**Autoscaling** — compute that scales itself with workload; consult it for CU sizing and runtime behaviour. https://neon.com/docs/introduction/autoscaling.md

**Scale to zero** — for idle-cost optimisation and suspend/resume behaviour, cold-start trade-offs included:

- Idle compute suspends automatically after 5 minutes by default. The timeout is configurable, and suspension can only be disabled on the Launch and Scale plans.
- The first query after a suspend typically pays a cold-start penalty of around hundreds of milliseconds.
- Storage stays active while compute is suspended.

https://neon.com/docs/introduction/scale-to-zero.md

**Instant restore** — point-in-time recovery without traditional backup-restore workflows:

- History windows depend on plan limits.
- Branches can be created from historical points in time.
- Time Travel queries support historical inspection.

https://neon.com/docs/introduction/branch-restore.md

**Read replicas** — dedicated read-only compute for read-heavy workloads, without duplicating storage:

- Replicas are read-only endpoints sharing the same storage.
- They are created quickly and scale independently of the primary compute.
- Typical uses: analytics, reporting, read-heavy APIs.

https://neon.com/docs/introduction/read-replicas.md

**Connection pooling** — safe, scalable connection management for serverless and high-concurrency environments:

- Neon pooling runs on PgBouncer.
- Adding `-pooler` to an endpoint hostname selects pooled connections.
- It matters most in serverless runtimes with bursty concurrency.

https://neon.com/docs/connect/connection-pooling.md

**IP allow lists** — restricting database access to trusted networks, IPs, or CIDR ranges. https://neon.com/docs/introduction/ip-allow.md

**Logical replication** — CDC pipelines, external Postgres sync, and replication-based data movement. Neon supports native logical replication workflows, useful for replicating to and from external Postgres systems. https://neon.com/docs/guides/logical-replication-guide.md

## Lakebase Search

Semantic, full-text, and hybrid search:

- Semantic search, including embeddings generated with the Neon AI Gateway: [Vector search](references/vector-search.md).
- Full-text search with BM25 ranking: [Full-text search](references/full-text-search.md).
- Combining semantic and lexical results: [Hybrid search](references/hybrid-search.md).
- Managing any of it through Drizzle ORM: [Managing Lakebase Search with Drizzle](references/lakebase-search-drizzle.md).

Further reading:

- [Get started with Lakebase Search](https://neon.com/docs/ai/lakebase-search-get-started)
- [`lakebase_vector` reference](https://neon.com/docs/extensions/lakebase-vector)
- [`lakebase_text` reference](https://neon.com/docs/extensions/lakebase-text)

## The pooled-versus-direct trap

Neon hands you two connection strings for one database: **pooled**, whose hostname carries the `-pooler` suffix, and **direct/unpooled**, without it. `neon env pull` writes them as `DATABASE_URL` and `DATABASE_URL_UNPOOLED`. The pooled route goes through PgBouncer in transaction mode, which cannot support session-level operations. Choose deliberately:

- **Pooled (`DATABASE_URL`)** — the application's normal query traffic, especially serverless and connection-per-request workloads.
- **Direct (`DATABASE_URL_UNPOOLED`)** — schema migrations (Prisma Migrate, Drizzle Kit, Alembic, and others), `pg_dump` / `pg_restore`, logical replication, `LISTEN`/`NOTIFY`, and anything depending on `SET` or other session state.

Running migrations, dumps, or replication over the pooled connection fails in ways that never mention pooling: Prisma Migrate reporting `prepared statement "s0" already exists`; a `SET search_path` that does not survive its own transaction, so the next query complains `relation "mytable" does not exist`; or a write intermittently landing in a read-only transaction (`SQLSTATE 25006`) inherited by a pooled backend from an earlier client. Migration tools usually accept both strings at once — Prisma's `directUrl` beside `url`, for example — so point that at the direct string instead of swapping `DATABASE_URL` and losing pooling for the application.
