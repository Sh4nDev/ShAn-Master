---
name: planning-and-task-breakdown
description: Turn work into an ordered set of tasks. Use when a spec or clear requirements need breaking into implementable pieces, when a task feels too large to begin, when scope needs estimating, or when parts could proceed in parallel.
---

# Planning Work and Breaking It Down

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## Why this matters

Split work into small tasks, each verifiable, each with explicit acceptance criteria. The quality of that split is what separates an agent that finishes reliably from one that produces a tangled mess. Every task should fit inside one focused session: implement it, test it, verify it.

Use this when:

- a spec needs converting into implementable units;
- a task feels too large or too vague to start;
- work will be parallelised across agents or sessions;
- scope has to be communicated to a human;
- the right implementation order is not obvious.

Skip it for single-file changes with obvious scope, or when the spec already contains well-formed tasks.

## The planning sequence

### Step 1 — Plan in read-only mode

Write no code yet. Instead:

- read the spec and the relevant parts of the codebase;
- identify the patterns and conventions already in use;
- map how components depend on each other;
- record risks and unknowns.

**Planning produces documents, not implementation**: a plan at `tasks/plan.md` and a task list in the task list target (default `tasks/todo.md`; see Output Files below).

### Step 2 — Draw the dependency graph

Work out what rests on what:

```
Database schema
    │
    ├── API models/types
    │       │
    │       ├── API endpoints
    │       │       │
    │       │       └── Frontend API client
    │       │               │
    │       │               └── UI components
    │       │
    │       └── Validation logic
    │
    └── Seed data / migrations
```

Build order follows the graph from the bottom up: foundations first.

### Step 3 — Slice vertically, not horizontally

Resist building all the database, then all the API, then all the UI. Build one complete feature path at a time.

**Horizontal (avoid):**
```
Task 1: Build entire database schema
Task 2: Build all API endpoints
Task 3: Build all UI components
Task 4: Connect everything
```

**Vertical (prefer):**
```
Task 1: User can create an account (schema + API + UI for registration)
Task 2: User can log in (auth schema + API + UI for login)
Task 3: User can create a task (task schema + API + UI for creation)
Task 4: User can view task list (query + API + UI for list view)
```

Each vertical slice ends with something working and testable.

### Step 4 — Write each task in a fixed shape

The same structure applies whether tasks live in the markdown list or as items in an external tracker:

```markdown
## Task [N]: [Short descriptive title]

**Description:** One paragraph explaining what this task accomplishes.

**Acceptance criteria:**
- [ ] [Specific, testable condition]
- [ ] [Specific, testable condition]

**Verification:**
- [ ] Tests pass: [the repository's focused-test command]
- [ ] Build succeeds: [the repository's build command]
- [ ] Manual check: [description of what to verify]

**Dependencies:** [Task numbers this depends on, or "None"]

**Files likely touched:**
- `src/path/to/file.ts`
- `tests/path/to/test.ts`

**Estimated scope:** [Small: 1-2 files | Medium: 3-5 files | Large: 5+ files]
```

### Step 5 — Order the tasks and add checkpoints

Sequence them so that:

1. dependencies come first (foundations before what rests on them);
2. the system is left working after every task;
3. a verification checkpoint lands after every 2–3 tasks;
4. high-risk work happens early, so it fails fast if it is going to fail.

Write checkpoints explicitly into the task list target:

```markdown
## Checkpoint: After Tasks 1-3
- [ ] All tests pass
- [ ] Application builds without errors
- [ ] Core user flow works end-to-end
- [ ] Review with human before proceeding
```

## How big should a task be?

| Size | Files | Scope | Example |
|------|-------|-------|---------|
| **XS** | 1 | Single function or config change | Add a validation rule |
| **S** | 1-2 | One component or endpoint | Add a new API endpoint |
| **M** | 3-5 | One feature slice | User registration flow |
| **L** | 5-8 | Multi-component feature | Search with filtering and pagination |
| **XL** | 8+ | **Too large — break it down further** | — |

Anything L or larger should be split. Agents do their best work on S and M tasks.

Split a task further when:

- it would run past one focused session (roughly 2+ hours of agent work);
- its acceptance criteria need more than 3 bullet points;
- it spans two or more independent subsystems (auth and billing, say);
- the title needs the word "and" — a reliable sign it is really two tasks.

## Where the output goes

- **Plan document** — `tasks/plan.md`, always markdown. Design decisions, risks, and open questions do not map cleanly onto individual tracker issues.
- **Task list** — recorded in the **task list target** defined below.

Create the `tasks/` directory if it is missing.

**An incomplete plan is never overwritten.** Before writing `tasks/plan.md` or `tasks/todo.md`, check whether they exist with unchecked tasks still in them:

- Same work, being replanned because the user asked to revise or extend it → update the files in place.
- Different work → **stop and ask.** Those unchecked tasks may be mid-build in another session. Do not delete, overwrite, or rename anything on your own initiative; surface the conflict and let the user choose — finish the old plan first, discard it explicitly, or say where the new plan belongs.

External trackers get the same protection: never bulk-close or delete another plan's open items to make room for yours.

### The task list target

Defined once, here; every other mention in this skill defers to this definition.

- **Default: `tasks/todo.md`**, a checklist-style markdown file. This is what the `/build` command and downstream tooling expect, so use it unless the project says otherwise.
- **External tracker:** if the project's agent rules (`CLAUDE.md`, `AGENTS.md`, and the like) or the user name an issue tracker — GitHub Issues, Jira, Linear, `bd`/beads — create one tracker item per task instead of `tasks/todo.md`. Map the Step 4 shape onto the tracker's fields: acceptance criteria and verification in the item body, dependencies through its linking mechanism (`bd dep add`, "blocked by", and so on). Checkpoints from Step 5 become tracker items too, or a checklist in the plan document when the tracker has no natural equivalent.

With an external tracker, say so in `tasks/plan.md` ("Tasks tracked in Linear project FOO", for example) so later steps and future sessions know where to look, and keep the plan's Task List section as an ordered index of tracker IDs or links rather than a duplicated checklist.

## Plan document template

```markdown
# Implementation Plan: [Feature/Project Name]

Source spec: [path to the spec this plan was generated from, e.g. SPEC.md or SPEC-<change>.md; omit if no spec]

## Overview
[One paragraph summary of what we're building]

## Architecture Decisions
- [Key decision 1 and rationale]
- [Key decision 2 and rationale]

## Task List

### Phase 1: Foundation
- [ ] Task 1: ...
- [ ] Task 2: ...

### Checkpoint: Foundation
- [ ] Tests pass, builds clean

### Phase 2: Core Features
- [ ] Task 3: ...
- [ ] Task 4: ...

### Checkpoint: Core Features
- [ ] End-to-end flow works

### Phase 3: Polish
- [ ] Task 5: ...
- [ ] Task 6: ...

### Checkpoint: Complete
- [ ] All acceptance criteria met
- [ ] Ready for review

## Risks and Mitigations
| Risk | Impact | Mitigation |
|------|--------|------------|
| [Risk] | [High/Med/Low] | [Strategy] |

## Open Questions
- [Question needing human input]
```

When tasks live in a tracker, that Task List section stays an ordered index of IDs or links, not a second copy of the checklist.

## Working in parallel

With several agents or sessions available:

- **Safe to parallelise:** independent feature slices, tests for features already implemented, documentation.
- **Must stay sequential:** database migrations, changes to shared state, dependency chains.
- **Needs coordination first:** features sharing an API contract — agree the contract, then parallelise.

## Excuses, and why they fail

| Excuse | Reality |
|---|---|
| "I'll figure it out as I go" | That road leads to a tangled mess and rework. Ten minutes of planning saves hours. |
| "The tasks are obvious" | Write them down regardless. Explicit tasks expose hidden dependencies and forgotten edge cases. |
| "Planning is overhead" | Planning is the task. Implementation without a plan is just typing. |
| "I can hold it all in my head" | Context windows are finite. A written plan survives session boundaries and compaction. |
| "The old `tasks/plan.md` is stale — replace it" | Unchecked tasks may be mid-build elsewhere. Overwriting destroys state that exists nowhere else. Stop and ask. |

## Warning signs

- Implementation starting with no written task list
- A `tasks/plan.md` or `tasks/todo.md` with unchecked tasks for different work overwritten without asking
- `tasks/todo.md` written despite a designated external tracker — or tasks scattered across both
- Tasks that say "implement the feature" with no acceptance criteria
- No verification steps anywhere in the plan
- Every task sized XL
- No checkpoints between tasks
- Dependency order never considered

## Before implementation begins

- [ ] Every task carries acceptance criteria
- [ ] Every task carries a verification step
- [ ] Dependencies are identified and correctly ordered
- [ ] Tasks sit in the task list target (default `tasks/todo.md`)
- [ ] No earlier incomplete plan was overwritten without explicit user confirmation
- [ ] No task touches more than about 5 files
- [ ] Checkpoints separate the major phases
- [ ] A human has reviewed and approved the plan

Acceptance criteria answer the per-task question "did we build the right thing?" They rest on the project-wide Definition of Done, the standing bar every task must clear before it counts as done. See `references/shared/definition-of-done.md`.
