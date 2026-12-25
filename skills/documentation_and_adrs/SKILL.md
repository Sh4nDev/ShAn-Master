---
name: documentation-and-adrs
description: Recording decisions and documentation, and catching docs that have drifted from the code they describe. Use when documenting an architecture decision (ADR) or the reasoning behind a design choice, changing public APIs, shipping features, suspecting docs are stale, working out which module docs are still accurate, or setting up a check so docs can't silently rot again.
---

# Documentation and ADRs

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## The point

Document decisions, not just code. The most valuable documentation captures the *why*: the context, constraints, and trade-offs behind a choice. Code shows *what* was built; documentation explains *why it was built this way* and *what else was considered*. That context is what future humans and agents working in the codebase actually need.

Use this when: making a significant architectural decision; choosing between competing approaches; adding or changing a public API; shipping a feature that alters user-facing behaviour; onboarding new team members (or agents); or catching yourself explaining the same thing repeatedly.

Don't use it to document obvious code, to restate in comments what the code already says, or to write docs for throwaway prototypes.

## Architecture Decision Records

ADRs record the reasoning behind significant technical decisions — the highest-value documentation you can write. Write one when: choosing a framework, library, or major dependency; designing a data model or schema; picking an authentication strategy; deciding an API architecture (REST vs GraphQL vs tRPC); choosing build tools, hosting, or infrastructure; or making any decision that would be expensive to reverse.

### Match the house convention first

Before creating an ADR, look at what the repository already does: existing ADRs, project instructions, ADR configuration or tooling (an `.adr-dir` file, for instance). An established convention beats the defaults below. Match:

- **Location and format** — `docs/adr/*.md`, `Documentation/Decisions/*.rst`, a MADR layout, an `adr-tools` setup: keep the existing directory, extension, and markup (Markdown vs reStructuredText).
- **Numbering and naming** — continue the sequence and filename pattern (`ADR-004-Title.rst`, `0004-title.md`); don't restart at 001 or introduce a second scheme.
- **Section headings** — reuse the project's heading set instead of imposing this template's.

If the evidence conflicts, surface the conflict rather than silently starting another scheme. Only fall back to the default template when no convention can be established.

### Default ADR template

Store ADRs in `docs/decisions/` with sequential numbering, unless the project already uses another location:

```markdown
# ADR-001: Use PostgreSQL for primary database

## Status
Proposed | Accepted | Superseded by ADR-XXX | Deprecated

## Date
2025-01-15

## Context
We need a primary database for the task management application. Key requirements:
- Relational data model (users, tasks, teams with relationships)
- ACID transactions for task state changes
- Support for full-text search on task content
- Managed hosting available (for small team, limited ops capacity)

## Decision
Use PostgreSQL with Prisma ORM.

## Alternatives Considered

### MongoDB
- Pros: Flexible schema, easy to start with
- Cons: Our data is inherently relational; would need to manage relationships manually
- Rejected: Relational data in a document store leads to complex joins or data duplication

### SQLite
- Pros: Zero configuration, embedded, fast for reads
- Cons: Limited concurrent write support, no managed hosting for production
- Rejected: Not suitable for multi-user web application in production

### MySQL
- Pros: Mature, widely supported
- Cons: PostgreSQL has better JSON support, full-text search, and ecosystem tooling
- Rejected: PostgreSQL is the better fit for our feature requirements

## Consequences
- Prisma provides type-safe database access and migration management
- We can use PostgreSQL's full-text search instead of adding Elasticsearch
- Team needs PostgreSQL knowledge (standard skill, low risk)
- Hosting on managed service (Supabase, Neon, or RDS)
```

### ADR lifecycle

```
PROPOSED → ACCEPTED → (SUPERSEDED or DEPRECATED)
```

Never delete an old ADR — it holds historical context. When a decision changes, write a new ADR that references and supersedes the old one.

## Inline documentation

Comment the *why*, not the *what*:

```typescript
// BAD: restates the code
// Increment counter by 1
counter += 1;

// GOOD: explains non-obvious intent
// Rate limit uses a fixed window that opens on the first request after the
// previous one expires, not on a clock schedule. Known gap: a client can spend
// the full limit just before a reset and again just after (2x in a moment)
if (now - windowStart > WINDOW_SIZE_MS) {
  counter = 0;
  windowStart = now;
}
```

And know when not to comment at all:

```typescript
// Self-explanatory code needs no comment
function calculateTotal(items: CartItem[]): number {
  return items.reduce((sum, item) => sum + item.price * item.quantity, 0);
}

// No TODO for things you should simply do now
// TODO: add error handling  ← just add it

// No commented-out code — delete it; git keeps the history
// const oldImplementation = () => { ... }
```

Document known gotchas where they bite:

```typescript
/**
 * IMPORTANT: This function must be called before the first render.
 * If called after hydration, it causes a flash of unstyled content
 * because the theme context isn't available during SSR.
 *
 * See ADR-003 for the full design rationale.
 */
export function initializeTheme(theme: Theme): void {
  // ...
}
```

## API documentation

For public APIs — REST, GraphQL, library interfaces — prefer documentation inline with the types in TypeScript:

```typescript
/**
 * Creates a new task.
 *
 * @param input - Task creation data (title required, description optional)
 * @returns The created task with server-generated ID and timestamps
 * @throws {ValidationError} If title is empty or exceeds 200 characters
 * @throws {AuthenticationError} If the user is not authenticated
 *
 * @example
 * const task = await createTask({ title: 'Buy groceries' });
 * console.log(task.id); // "task_abc123"
 */
export async function createTask(input: CreateTaskInput): Promise<Task> {
  // ...
}
```

For REST APIs, an OpenAPI/Swagger description:

```yaml
paths:
  /api/tasks:
    post:
      summary: Create a task
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateTaskInput'
      responses:
        '201':
          description: Task created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Task'
        '422':
          description: Validation error
```

## README structure

Every project README should cover:

```markdown
# Project Name

One-paragraph description of what this project does.

## Quick Start
1. Clone the repo
2. Install dependencies: `npm install`
3. Set up environment: `cp .env.example .env`
4. Run the dev server: `npm run dev`

## Commands
| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server |
| `npm test` | Run tests |
| `npm run build` | Production build |
| `npm run lint` | Run linter |

## Architecture
Brief overview of the project structure and key design decisions.
Link to ADRs for details.

## Contributing
How to contribute, coding standards, PR process.
```

## Changelog maintenance

For shipped features, keep a changelog like:

```markdown
# Changelog

## [1.2.0] - 2025-01-20
### Added
- Task sharing: users can share tasks with team members (#123)
- Email notifications for task assignments (#124)

### Fixed
- Duplicate tasks appearing when rapidly clicking create button (#125)

### Changed
- Task list now loads 50 items per page (was 20) for better UX (#126)
```

## Documentation for agents

AI agents read docs too, so keep their context sources healthy: **CLAUDE.md / rules files** recording project conventions for agents to follow; **spec files** kept current so agents build the right thing; **ADRs** explaining why past decisions were made, which prevents re-deciding them; and **inline gotchas** that keep agents out of known traps.

## Prose review

Once the technical content checks out, review the prose for its readers. Clearer wording must never change the decision or its limits.

1. Mark what must survive the edit: names, numbers and units, commands, paths, links, conditions, trade-offs, and uncertainty. Verify them against the available code and decision context; flag anything you can't substantiate.
2. Swap stock introductions, promotional adjectives, and repeated summaries for the concrete information the reader needs. Never replace an unsupported claim with an invented example or a stronger guarantee. Keep necessary technical repetition and the project's established terminology.
3. Compare the edited document against the original and its sources. Restore any lost qualifier or caveat, confirm command and code examples still work as documented, and explain unresolved factual questions rather than polishing them away.

## Documentation drift

A doc that was true when written still sounds authoritative after the code moves on. Judge staleness from version control, not from how confident the prose feels:

```bash
code=$(git log -1 --format=%H -- src/rate-limiter.js)
doc=$(git log -1 --format=%H -- docs/rate-limiter.md)
shallow=$(git rev-parse --git-path shallow)
if [ -z "$code" ] || [ -z "$doc" ]; then echo "can't tell: no commit touches one of the paths"
elif [ -f "$shallow" ] && grep -qx -e "$code" -e "$doc" "$shallow"; then
  echo "can't tell: shallow boundary commit, older history was not fetched"
elif [ "$code" = "$doc" ]; then echo "current: changed together"
elif git merge-base --is-ancestor "$doc" "$code"; then echo "stale: code changed after the doc"
elif git merge-base --is-ancestor "$code" "$doc"; then echo "current: doc changed after the code"
else echo "can't tell"; fi
```

Unordered history — divergent branches, a rebase, a pair cut apart by a shallow boundary — means "can't tell". Say exactly that; never report it as current. A shallow clone fails at its boundary, where git treats the oldest fetched commit as a root: every path last changed below the cut resolves to that commit, so two such paths compare equal and the check reports "current: changed together" for files that never moved together. With `--depth 1` the boundary is the tip, which is why every path resolves to it. When both commits are newer than the boundary, nothing the check reads was cut off and the normal answer stands — so don't bail out merely because the clone is shallow. CI checkouts are shallow by default, so fetch history (`git fetch --unshallow`) before answering when the answer matters. Two empty answers — a renamed path, a typo, an untracked file — are likewise no evidence of a shared change.

When correcting a doc that has a change log, append a dated entry saying why it changed. Never rewrite or collapse earlier entries: git keeps the old text, but the log is the only record of the reasons.

## Excuses that don't hold

| Rationalization | Reality |
|---|---|
| "The code is self-documenting" | Code shows what. It doesn't show why, which alternatives were rejected, or what constraints apply. |
| "We'll write docs when the API stabilizes" | APIs stabilize faster when documented — the doc is the first test of the design. |
| "Nobody reads docs" | Agents do. Future engineers do. Your three-months-later self does. |
| "ADRs are overhead" | A 10-minute ADR prevents a 2-hour debate about the same decision six months later. |
| "Comments get outdated" | Comments on *why* are stable; comments on *what* rot — which is why you only write the former. |
| "I'll tidy the change log while I'm in here" | Git holds the old text; the log holds the reasons. Rewriting it destroys the only copy of the reasoning. |

## Red flags

- Architectural decisions with no written rationale
- Public APIs with no documentation or types
- A README that doesn't explain how to run the project
- Commented-out code instead of deletion
- TODO comments lingering for weeks
- No ADRs in a project full of significant architectural choices
- Documentation restating the code instead of explaining intent
- A change log rewritten rather than appended to
- A doc called current when the commit order of doc and code couldn't be determined

## Verification

After documenting:

- [ ] ADRs exist for all significant architectural decisions
- [ ] README covers quick start, commands, and architecture overview
- [ ] API functions carry parameter and return-type documentation
- [ ] Known gotchas documented inline where they matter
- [ ] No commented-out code remains
- [ ] Rules files (CLAUDE.md etc.) are current and accurate
- [ ] Prose edits preserve source details, trade-offs, and qualifiers without adding unsupported guarantees
- [ ] Change logs appended to, not rewritten
- [ ] A doc whose staleness couldn't be determined is reported as "can't tell", not current
