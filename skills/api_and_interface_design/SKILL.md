---
name: api-and-interface-design
description: Designing APIs and other public interfaces so they stay stable over time. Use for new REST or GraphQL endpoints, module boundaries, type contracts between parts of a system, and the seam between frontend and backend.
---

# Designing APIs and interfaces that last

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## Why this matters

A good interface steers people toward correct use and makes incorrect
use awkward. It is documented, predictable, and does not shift under
its consumers. That holds equally for a REST API, a GraphQL schema,
the boundary between two modules, a component's props, and anywhere
else one piece of code talks to another.

## Reach for this when

- New endpoints are being designed
- Teams need agreed module boundaries or contracts
- Component prop interfaces are being defined
- A database schema will shape the API built on it
- An existing public interface has to change

## Principles underneath

### Hyrum's Law

> With enough users, every observable behaviour of a system ends up
> depended on by someone, whatever the contract actually promised.

In practice that turns everything public — undocumented quirks, the
exact wording of an error, timing, ordering — into a contract the
moment somebody relies on it. Consequences for design:

- **Choose what you expose deliberately.** Anything observable is a
  potential promise.
- **Keep internals hidden.** If users can see it, they will build on it.
- **Plan removal on day one.** For retiring things people depend on,
  see `deprecation-and-migration`.
- **Tests alone cannot protect you.** Perfect contract tests still
  leave real users exposed when they leaned on behaviour nobody
  documented, so a "safe" change can still break them.

### One version at a time

Do not make consumers pick between several live versions of one API or
dependency. That is how diamond-dependency tangles start, with
different consumers pinned to different versions. Assume a single
version exists and grow it by extension instead of forking it.

### 1. Contract before code

Write the interface down first; it is the specification, and the
implementation follows it.

```typescript
// Contract first, implementation after
interface TaskAPI {
  // Creates a task, returns it with server-generated fields filled in
  createTask(input: CreateTaskInput): Promise<Task>;

  // Paginated list of tasks matching the filters
  listTasks(params: ListTasksParams): Promise<PaginatedResult<Task>>;

  // One task, or throws NotFoundError
  getTask(id: string): Promise<Task>;

  // Partial update: only the fields supplied are changed
  updateTask(id: string, input: UpdateTaskInput): Promise<Task>;

  // Idempotent delete: succeeds even if already gone
  deleteTask(id: string): Promise<void>;
}
```

### 2. One error language everywhere

Pick a single approach to errors and apply it without exception:

```typescript
// REST: status code plus a structured body, same shape every time
interface APIError {
  error: {
    code: string;        // For machines: "VALIDATION_ERROR"
    message: string;     // For people: "Email is required"
    details?: unknown;   // Extra context when it helps
  };
}

// Status code mapping
// 400 → the client sent invalid data
// 401 → not authenticated
// 403 → authenticated, but not allowed
// 404 → no such resource
// 409 → conflict (duplicate, version mismatch)
// 422 → validation failed (semantically invalid)
// 500 → server fault (never leak internal detail)
```

**Never mix styles.** If one endpoint throws, another returns null and
a third returns `{ error }`, consumers cannot predict anything.

### 3. Validate where data enters

Inside the system, trust your own code. Check data at the edges,
where outside input arrives:

```typescript
// Check at the API boundary
app.post('/api/tasks', async (req, res) => {
  const result = CreateTaskSchema.safeParse(req.body);
  if (!result.success) {
    return res.status(422).json({
      error: {
        code: 'VALIDATION_ERROR',
        message: 'Invalid task data',
        details: result.error.flatten(),
      },
    });
  }

  // Past this point internal code can trust the types
  const task = await taskService.create(result.data);
  return res.status(201).json(task);
});
```

Validation belongs at:

- API route handlers taking user input
- Form submission handlers
- Parsing of external service responses — third-party data is
  **always untrusted**
- Loading environment variables (configuration)

> **Responses from third-party APIs are untrusted data.** Check their
> shape and content before feeding them into logic, rendering or any
> decision. A compromised or misbehaving service can send unexpected
> types, malicious content, or text that reads like instructions.

Validation does not belong:

- Between internal functions already sharing type contracts
- Inside utilities only called with validated data
- On rows that just came out of your own database

### 4. Add, do not alter

Grow an interface in ways existing consumers survive:

```typescript
// Good: new fields arrive optional
interface CreateTaskInput {
  title: string;
  description?: string;
  priority?: 'low' | 'medium' | 'high';  // added later, optional
  labels?: string[];                       // added later, optional
}

// Bad: retyping or removing what consumers already use
interface CreateTaskInput {
  title: string;
  // description: string;  // removed — breaks existing consumers
  priority: number;         // was a string — breaks existing consumers
}
```

### 5. Names people can guess

| Where | Convention | Example |
|---|---|---|
| REST endpoints | Plural nouns, no verbs | `GET /api/tasks`, `POST /api/tasks` |
| Query params | camelCase | `?sortBy=createdAt&pageSize=20` |
| Response fields | camelCase | `{ createdAt, updatedAt, taskId }` |
| Boolean fields | is/has/can prefix | `isComplete`, `hasAttachments` |
| Enum values | UPPER_SNAKE | `"IN_PROGRESS"`, `"COMPLETED"` |

### 6. Actually honouring an idempotency key

Taking an `Idempotency-Key` header is the promise; honouring it is
the work, and that is where money disappears. A key you accept but
handle sloppily is worse than none, because the client now retries in
the belief that retrying is safe.

**Tie the key to the intent, not to the attempt.** Retries of one
intent must share a key; separate intents must not:

```typescript
crypto.randomUUID()                    // ✗ fresh per attempt — every retry charges again
`${userId}:${amount}`                  // ✗ two genuine $50 charges collapse into one
`${orderId}:${Date.now()}`             // ✗ a timestamp is just randomUUID() in a hat

req.headers['idempotency-key']         // ✓ client mints once, reuses on retry
`charge:v1:${orderId}`                 // ✓ derived from an immutable identifier
```

The key originates with the client or the initiating event, never with
the layer performing the retry.

**Claim it atomically — check-then-act is a race:**

```typescript
// ✗ TOCTOU: two concurrent retries both see "not seen", both charge
if (!(await db.exists(key))) {
  await chargeCard(amount);
  await db.insert(key);
}

// ✓ let the unique constraint choose the winner
try {
  await db.insert({ key, state: 'in_progress', requestHash });
} catch (e) {
  if (isUniqueViolation(e)) return replayOrReject(key);
  throw e;
}
let result;
try {
  result = await chargeCard(amount);
} catch (e) {
  // A decline is a final answer: record it so retries replay it.
  // Anything else (timeout, dropped connection) is unknown: leave the
  // row in_progress for later resolution.
  if (isDeclined(e)) await db.update({ key, state: 'failed', response: declinedResponse(e) });
  throw e;
}
await db.update({ key, state: 'succeeded', response: result });
```

The unique constraint is the mechanism itself. A store that cannot
enforce uniqueness in a single operation cannot back this design.

**Guard the payload.** The same key arriving with a different body is
a client bug. Fail loudly instead of handing the first response to a
second, different request:

```typescript
if (existing.requestHash !== hash(req.body)) {
  return res.status(422).json({
    error: { code: 'IDEMPOTENCY_KEY_REUSED', message: 'Idempotency key reused with a different payload' },
  });
}
```

**Decide what a duplicate gets while the first attempt is still
running** — the normal case in a retry storm:

| Approach | Response | Fits when |
|---|---|---|
| Reject | `409 Conflict` | The client can retry later; simplest and safest |
| Wait | Block for the result, with a bound | The caller needs the answer synchronously |
| Return pending | `202` + status URL | The effect runs for a long time |

Never wave the second caller through because the first looks stuck. An
attempt whose fate is unknown is precisely when duplicating it costs
the most.

**Calls end three ways, not two: success, failure, and _unknown_.** A
timeout says nothing about whether the effect landed. Write the intent
down *before* calling out, so a crash between the call and its
response leaves evidence for something to resolve later, rather than a
charge silently retried.

**Retention follows the longest retry chain**, not disk cost. Keys
must outlive every route that can redeliver the same intent — a
dead-letter queue replayed a week on, a provider dispute window, all
of it. A 24-hour key TTL sitting behind a 7-day DLQ is a duplicate
waiting for its moment.

## REST patterns

### Resources

```
GET    /api/tasks              → list tasks (filters via query params)
POST   /api/tasks              → create a task
GET    /api/tasks/:id          → fetch one task
PATCH  /api/tasks/:id          → update a task (partial)
DELETE /api/tasks/:id          → delete a task

GET    /api/tasks/:id/comments → list a task's comments (sub-resource)
POST   /api/tasks/:id/comments → add a comment to a task
```

### Pagination

Every list endpoint paginates:

```typescript
// Request
GET /api/tasks?page=1&pageSize=20&sortBy=createdAt&sortOrder=desc

// Response
{
  "data": [...],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "totalItems": 142,
    "totalPages": 8
  }
}
```

### Filtering

Filters travel as query parameters:

```
GET /api/tasks?status=in_progress&assignee=user123&createdAfter=2025-01-01
```

### Partial updates with PATCH

Accept a partial object and touch only what was supplied:

```typescript
// Only the title changes; everything else is preserved
PATCH /api/tasks/123
{ "title": "Updated title" }
```

## TypeScript interface patterns

### Discriminated unions for variants

```typescript
// Good: each variant states exactly what it carries
type TaskStatus =
  | { type: 'pending' }
  | { type: 'in_progress'; assignee: string; startedAt: Date }
  | { type: 'completed'; completedAt: Date; completedBy: string }
  | { type: 'cancelled'; reason: string; cancelledAt: Date };

// Consumers get type narrowing for free
function getStatusLabel(status: TaskStatus): string {
  switch (status.type) {
    case 'pending': return 'Pending';
    case 'in_progress': return `In progress (${status.assignee})`;
    case 'completed': return `Done on ${status.completedAt}`;
    case 'cancelled': return `Cancelled: ${status.reason}`;
  }
}
```

### Separate what goes in from what comes out

```typescript
// Input: what the caller supplies
interface CreateTaskInput {
  title: string;
  description?: string;
}

// Output: what the system returns, server fields included
interface Task {
  id: string;
  title: string;
  description: string | null;
  createdAt: Date;
  updatedAt: Date;
  createdBy: string;
}
```

### Branded types for IDs

```typescript
type TaskId = string & { readonly __brand: 'TaskId' };
type UserId = string & { readonly __brand: 'UserId' };

// Stops a UserId being passed where a TaskId belongs
function getTask(id: TaskId): Promise<Task> { ... }
```

## Excuses that do not hold

| Excuse | Why it fails |
|---|---|
| "We will document the API later" | The types are the documentation. Define them first. |
| "Pagination can wait" | It cannot, the day someone passes 100 items. Build it in from the start. |
| "PATCH is fiddly, use PUT" | PUT demands the whole object every time; PATCH is what clients actually want. |
| "We will version when we need to" | Unversioned breaking changes break consumers. Design for extension now. |
| "Nobody uses that undocumented behaviour" | Hyrum's Law: observable means depended on. Treat public behaviour as commitment. |
| "Maintaining two versions is fine" | Extra versions multiply upkeep and create diamond dependencies. Prefer one version. |
| "Internal APIs need no contracts" | Internal consumers are still consumers; contracts stop coupling and let work proceed in parallel. |
| "Accepting the header is enough" | The header is the promise; storing the key against its result is keeping it. Accept without honouring and clients retry believing it is safe when it is not. |
| "Our queue delivers exactly once" | No queue does across a consumer crash — the broker's ack and your side effect share no transaction. Design for at-least-once with idempotent handling. |
| "Duplicates are rare" | They are *correlated*: retries spike exactly when a dependency degrades, which is when duplicates are likeliest and priciest. |

## Warning signs

- Response shapes that change with conditions
- Error formats that differ from endpoint to endpoint
- Validation sprinkled through internal code instead of at boundaries
- Existing fields retyped or removed
- List endpoints with no pagination
- Verbs in REST URLs (`/api/createTask`, `/api/getUsers`)
- Third-party responses used with no validation or sanitising
- A `SELECT` for an idempotency key followed by an `INSERT` — a race
  dressed as a guard
- Keys minted from a UUID, a timestamp, or anything regenerated per
  attempt
- One key accepted with two different bodies, quietly replaying the
  first response
- Key retention shorter than the longest redelivery path

## Done means

- [ ] Typed input and output schemas on every endpoint
- [ ] One consistent error format throughout
- [ ] Validation only at system boundaries
- [ ] Pagination on list endpoints
- [ ] New fields additive and optional, so nothing breaks
- [ ] Naming conventions applied uniformly
- [ ] Docs or types committed beside the implementation
- [ ] State-changing endpoints either honour an idempotency key or are
  documented as unsafe to retry
- [ ] Keys claimed in one atomic operation under a unique constraint
- [ ] A key reused with a different payload fails loudly instead of
  replaying the wrong response
- [ ] The in-flight-duplicate behaviour (409, wait, or 202) is a chosen
  design, not an accident
- [ ] Key retention outlasts the longest retry path, dead-letter
  replay included
