---
name: incremental-implementation
description: Land changes in thin slices that can each be verified on their own. Use for any feature or change spanning more than one file, when picking up the next task from a plan, when rolling something out behind a feature flag, when a large amount of code is about to be written in one go, or when a task feels too big for a single step.
---

# Building in Thin Slices

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## The idea

Grow the system one narrow vertical slice at a time: build a piece, test it, confirm it works, then widen. Never attempt a whole feature in a single pass. Every increment should leave the system working and testable — that discipline is what makes large features tractable.

Reach for this when:

- a change touches several files;
- a new feature is being built from a task breakdown;
- existing code is being refactored;
- you catch yourself about to write more than roughly 100 lines before testing anything.

Skip it for a single-file, single-function change whose scope is already minimal.

## The cycle each slice follows

```
Implement ──→ Test ──→ Verify ──→ Commit ──→ next slice
    ▲                                            │
    └────────────────────────────────────────────┘
```

1. **Implement** the smallest piece that is complete on its own.
2. **Test** it — run the suite, or write a test if none exists yet.
3. **Verify** the result genuinely behaves: tests green, build succeeding, a manual check where that helps.
4. **Commit** with a message that describes the slice (see `git-workflow-and-versioning` for atomic-commit guidance).
5. **Continue** from there. Carry the working system forward; do not restart.

## Ways to cut the slices

### Vertically, through the whole stack (preferred)

One complete path at a time:

```
Slice 1: Create a task (DB + API + basic UI)
    → tests pass; a user can create a task in the UI

Slice 2: List tasks (query + API + UI)
    → tests pass; a user can see their tasks

Slice 3: Edit a task (update + API + UI)
    → tests pass; a user can modify tasks

Slice 4: Delete a task (delete + API + UI + confirmation)
    → tests pass; full CRUD is complete
```

Every slice delivers something that works end to end.

### Contract first, when front and back proceed in parallel

```
Slice 0:  Agree the API contract (types, interfaces, OpenAPI spec)
Slice 1a: Backend built against the contract, with API tests
Slice 1b: Frontend built against mock data shaped like the contract
Slice 2:  Integrate, then test end to end
```

### Riskiest part first

```
Slice 1: Prove the WebSocket connection works (highest uncertainty)
Slice 2: Real-time task updates on the proven connection
Slice 3: Offline support and reconnection
```

If slice 1 collapses, you learn that before investing in slices 2 and 3.

## Rules that keep slices honest

### Simplicity before cleverness

Before coding, ask what the simplest thing that could work would be. Afterwards, interrogate what you wrote:

- Could this be fewer lines?
- Is each abstraction earning the complexity it adds?
- Would a staff engineer ask "why didn't you just…?"
- Are you solving the current task, or hypothetical future ones?

```
SIMPLICITY CHECK:
✗ A generic EventBus with a middleware pipeline, for one notification
✓ A plain function call

✗ An abstract factory for two similar components
✓ Two straightforward components sharing utilities

✗ A config-driven form builder for three forms
✓ Three form components
```

Three similar lines beat a premature abstraction. Write the naive, obviously correct version first; optimise only once tests have proven correctness.

### Stay inside the scope

Touch only what the task requires. That means no:

- "cleaning up" code that merely sits next to your change;
- refactoring imports in files you are not otherwise modifying;
- deleting comments you do not fully understand;
- adding unrequested features because they seem useful;
- modernising syntax in files you are only reading.

Something outside scope worth fixing gets noted, not fixed:

```
NOTICED BUT NOT TOUCHING:
- src/utils/format.ts has an unused import (unrelated to this task)
- The auth middleware could use better error messages (separate task)
→ Want me to create tasks for these?
```

### One logical change per increment

**Bad:** a single commit adding a component, refactoring another, and changing build config.
**Good:** three commits, one per change.

### Always leave it compilable

After every increment the project builds and the existing tests pass. A broken tree between slices is never acceptable.

### Hide unfinished work behind flags

When increments must merge before a feature is ready for users:

```typescript
// Feature flag for work-in-progress
const ENABLE_TASK_SHARING = process.env.FEATURE_TASK_SHARING === 'true';

if (ENABLE_TASK_SHARING) {
  // New sharing UI
}
```

Small pieces can then land on the main branch without exposing half-built behaviour.

### Default to the safe behaviour

```typescript
// Safe: disabled by default, opt-in
export function createTask(data: TaskInput, options?: { notify?: boolean }) {
  const shouldNotify = options?.notify ?? false;
  // ...
}
```

### Keep every increment revertible

- Additive changes — new files, new functions — revert cleanly.
- Edits to existing code stay minimal and focused.
- A database migration ships with its rollback counterpart.
- Deleting something and replacing it belong in separate commits, not one.

## Directing an agent this way

Be explicit about both halves of the boundary — what this increment includes and what it excludes:

```
"Let's implement Task 3 from the plan.

Start with just the database schema change and the API endpoint.
Don't touch the UI yet — we'll do that in the next increment.

After implementing, run the repository's test and build commands to
verify nothing is broken."
```

## Checking an increment

Verify with the repository's own commands (the test-driven-development skill's "Discover the Stack First" section explains how to find them):

- [ ] The change does one thing, completely
- [ ] Existing tests still pass (`npm test`, `./gradlew test`, `pytest`, … — whatever this repo uses)
- [ ] The build succeeds
- [ ] Type checking passes where the stack has one (`npx tsc --noEmit`, `mypy`, …)
- [ ] Linting passes
- [ ] The new behaviour works as intended
- [ ] The slice is committed with a descriptive message

Run each verification command after a change that could affect it. Once a command has passed, repeating it on unchanged code adds no information — run it again after further edits, not for reassurance.

## Excuses, and why they fail

| Excuse | Reality |
|---|---|
| "I'll test it all at the end" | Bugs compound: a fault in slice 1 quietly corrupts slices 2–5. Test each slice. |
| "Doing it all at once is faster" | It feels faster, until something breaks somewhere inside 500 changed lines. |
| "Too small to commit separately" | Small commits cost nothing. Large ones hide bugs and make rollbacks painful. |
| "The feature flag can come later" | Incomplete work should not be user-visible. Flag it now. |
| "This refactor is small enough to include" | Mixing refactors with features makes both harder to review and debug. Separate them. |
| "Run the build again, just to be sure" | On unchanged code a repeat run proves nothing. Re-run after edits, not as comfort. |

## Warning signs

- Over 100 lines written without running tests
- Several unrelated changes bundled into one increment
- Scope creep phrased as "let me just quickly add this too"
- Test/verify steps skipped in the name of speed
- Build or tests left broken between increments
- Large uncommitted changes piling up
- Abstractions built before a third use case demands them
- Files outside the task touched "while I'm here"
- New utility files created for one-off operations
- The same build/test command run twice with no code change in between

## Final verification

Once every increment of a task is in:

- [ ] Each increment was tested and committed individually
- [ ] The full test suite passes
- [ ] The build is clean
- [ ] The feature behaves end to end as specified
- [ ] Nothing remains uncommitted

Per-increment checks are the local gate. Before calling a task done, also apply the project-wide Definition of Done — the standing bar every increment must clear regardless of task. See `references/shared/definition-of-done.md`.
