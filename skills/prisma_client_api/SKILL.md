---
name: prisma-client-api
description: Reference for the Prisma Client API — model queries, filters, operators, and client-level methods. Use it while writing database queries, doing CRUD work, filtering records, or configuring the client. Triggers include "prisma query", "findMany", "create", "update", "delete", and "$transaction".
license: MIT
metadata:
  opencode/autoinvoke: true
  author: prisma
  version: "7.9.1"
---

# Prisma Client API at a Glance

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

A working map of Prisma Client for current projects: how model queries are shaped, how filtering and relations behave, and which methods live on the client itself.

## Reach for this when

- You are writing queries through Prisma Client
- You need create, read, update, or delete operations
- Records have to be filtered or sorted
- Relations are involved
- Several writes must succeed or fail together in a transaction
- Client options need configuring

## Categories, in priority order

| Priority | Category | Weight | Prefix |
|----------|----------|--------|--------|
| 1 | Client Construction | HIGH | `constructor` |
| 2 | Model Queries | CRITICAL | `model-queries` |
| 3 | Query Shape | HIGH | `query-options` |
| 4 | Filtering | HIGH | `filters` |
| 5 | Relations | HIGH | `relations` |
| 6 | Transactions | CRITICAL | `transactions` |
| 7 | Raw SQL | CRITICAL | `raw-queries` |
| 8 | Client Methods | MEDIUM | `client-methods` |

What each prefix covers:

- `constructor` — building `PrismaClient`, wiring an adapter, logging, SQL commenter plugins
- `model-queries` — CRUD plus the bulk variants
- `query-options` — `select`, `include`, `omit`, ordering, pagination
- `filters` — scalar and logical filter operators
- `relations` — reading relations and writing them nested
- `transactions` — both the array form and the interactive form
- `raw-queries` — using `$queryRaw` and `$executeRaw` safely
- `client-methods` — lifecycle calls, extensions, and `satisfies` patterns for `prisma-client`

## Constructing the client

```typescript
import { PrismaClient } from '../generated/client'
import { PrismaPg } from '@prisma/adapter-pg'

const adapter = new PrismaPg({
  connectionString: process.env.DATABASE_URL
})

const prisma = new PrismaClient({ adapter })
```

## Methods on a model

| Method | What it does |
|--------|--------------|
| `findUnique()` | Fetch one record by a unique field |
| `findUniqueOrThrow()` | Same, but throw when nothing matches |
| `findFirst()` | Fetch the first record that matches |
| `findFirstOrThrow()` | Same, but throw when nothing matches |
| `findMany()` | Fetch every matching record |
| `create()` | Insert one record |
| `createMany()` | Insert several records at once |
| `createManyAndReturn()` | Insert several and hand them back |
| `update()` | Change one record |
| `updateMany()` | Change every matching record |
| `updateManyAndReturn()` | Change several and hand them back |
| `upsert()` | Update if present, create if not |
| `delete()` | Remove one record |
| `deleteMany()` | Remove every matching record |
| `count()` | Count matching records |
| `aggregate()` | Compute aggregates such as sum or average |
| `groupBy()` | Group records and aggregate within groups |

## Options that shape a query

| Option | Purpose |
|--------|---------|
| `where` | The filter conditions |
| `select` | Which fields come back |
| `include` | Which relations get loaded |
| `omit` | Which fields stay out |
| `orderBy` | Sort order |
| `take` | Cap on how many rows return |
| `skip` | Rows to skip, for offset pagination |
| `cursor` | Cursor-based pagination |
| `distinct` | Collapse to unique values |

## Methods on the client itself

| Method | Purpose |
|--------|---------|
| `$connect()` | Open the database connection explicitly |
| `$disconnect()` | Close it |
| `$transaction()` | Run work as one transaction |
| `$queryRaw()` | Run a raw SQL query |
| `$executeRaw()` | Run a raw SQL command |
| `$on()` | Subscribe to client events |
| `$extends()` | Attach extensions |

## Worked examples

Reading records:

```typescript
// By a unique field
const user = await prisma.user.findUnique({
  where: { email: 'alice@prisma.io' }
})

// Filtered, sorted, and capped
const users = await prisma.user.findMany({
  where: { role: 'ADMIN' },
  orderBy: { createdAt: 'desc' },
  take: 10
})
```

Creating, with a nested relation write and the relation loaded back:

```typescript
const user = await prisma.user.create({
  data: {
    email: 'alice@prisma.io',
    name: 'Alice',
    posts: {
      create: { title: 'Hello World' }
    }
  },
  include: { posts: true }
})
```

Updating one record:

```typescript
const user = await prisma.user.update({
  where: { id: 1 },
  data: { name: 'Alice Smith' }
})
```

Deleting one record:

```typescript
await prisma.user.delete({
  where: { id: 1 }
})
```

Grouping writes into a transaction:

```typescript
const [user, post] = await prisma.$transaction([
  prisma.user.create({ data: { email: 'alice@prisma.io' } }),
  prisma.post.create({ data: { title: 'Hello', authorId: 1 } })
])
```

## Deeper reference files

```
references/constructor.md        - options for the PrismaClient constructor
references/model-queries.md      - CRUD operations in detail
references/query-options.md      - select, include, omit, where, orderBy
references/filters.md            - filter conditions and operators
references/relations.md          - relation queries and nested writes
references/transactions.md       - the transaction API
references/raw-queries.md        - $queryRaw and $executeRaw
references/client-methods.md     - $connect, $disconnect, $on, $extends
```

## Filter operators

| Operator | Meaning |
|----------|---------|
| `equals` | Exactly this value |
| `not` | Anything except this value |
| `in` | One of the values in the array |
| `notIn` | None of the values in the array |
| `lt`, `lte` | Below, or at most |
| `gt`, `gte` | Above, or at least |
| `contains` | Substring present |
| `startsWith` | String begins this way |
| `endsWith` | String ends this way |
| `mode` | Case-sensitivity control |

## Filtering through relations

| Operator | Meaning |
|----------|---------|
| `some` | One or more related records match |
| `every` | Every related record matches |
| `none` | No related record matches |
| `is` | The related record matches (one-to-one) |
| `isNot` | The related record does not match |

## Further reading

- [Prisma Client API Reference](https://www.prisma.io/docs/orm/reference/prisma-client-reference)
- [CRUD Operations](https://www.prisma.io/docs/orm/prisma-client/queries/crud)
- [Filtering and Sorting](https://www.prisma.io/docs/orm/prisma-client/queries/filtering-and-sorting)

## Using this skill

Find your category in the priority table, then open the matching reference file for the implementation detail and examples.
