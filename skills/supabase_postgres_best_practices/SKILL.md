---
name: supabase-postgres-best-practices
description: "Postgres guidance maintained by Supabase, applicable wherever Postgres runs. Load BEFORE writing or changing anything inside a Postgres database: tables and columns (including type choices), schema design, migrations and declarative schema files, RLS policies and their tests, indexes, triggers, database functions, queues and scheduled jobs (pg_cron, pgmq), vector/semantic search (pgvector), restoring dumps (pg_restore) or importing data. Also load when diagnosing slow queries, high CPU, timeouts, EXPLAIN plans, connection exhaustion, locking, bloat, or rows leaking to the wrong user or tenant. Not merely a performance guide — schema, migration, security, and SQL authoring need these rules too, even for a one-column change or a single query."
license: MIT
metadata:
  author: supabase
  version: "1.1.1"
  organization: Supabase
  date: January 2026
  abstract: A comprehensive Postgres performance guide for developers using Supabase and Postgres, with rules across 8 categories ranked by impact from critical (query performance, connection management) to incremental (advanced features). Each rule explains the reasoning, shows incorrect versus correct SQL, analyses query plans, and gives concrete performance metrics to guide automated optimisation and code generation.
---

# Postgres Best Practices (Supabase)

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

A thorough performance-optimisation guide for Postgres, maintained by Supabase. Its rules span eight categories, ordered by impact, to steer automated query optimisation and schema design.

## When these rules apply

Consult them while:

- Writing SQL or designing schemas
- Adding indexes or optimising queries
- Reviewing database performance problems
- Configuring connection pooling or scaling
- Tuning for Postgres-specific features
- Working with Row-Level Security (RLS)

## Categories, in priority order

| Priority | Category | Impact | Prefix |
|----------|----------|--------|--------|
| 1 | Query Performance | CRITICAL | `query-` |
| 2 | Connection Management | CRITICAL | `conn-` |
| 3 | Security & RLS | CRITICAL | `security-` |
| 4 | Schema Design | HIGH | `schema-` |
| 5 | Concurrency & Locking | MEDIUM-HIGH | `lock-` |
| 6 | Data Access Patterns | MEDIUM | `data-` |
| 7 | Monitoring & Diagnostics | LOW-MEDIUM | `monitor-` |
| 8 | Advanced Features | LOW | `advanced-` |

## Using the rule files

Each rule has its own file with detailed explanation and SQL examples:

```
references/query-missing-indexes.md
references/query-partial-indexes.md
references/_sections.md
```

Inside a rule file you will find:

- Why the rule matters, briefly
- An incorrect SQL example, explained
- A correct SQL example, explained
- EXPLAIN output or metrics where relevant
- Further context and references
- Supabase-specific notes where they apply

## References

- https://www.postgresql.org/docs/current/
- https://supabase.com/docs
- https://wiki.postgresql.org/wiki/Performance_Optimization
- https://supabase.com/docs/guides/database/overview
- https://supabase.com/docs/guides/auth/row-level-security
