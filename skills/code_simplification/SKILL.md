---
name: code-simplification
description: Making code clearer without changing what it does. Use when refactoring for readability while preserving behaviour, when working code is harder to read, maintain or extend than it should be, when reviewing code that has gathered needless complexity, and when asked to simplify, tidy or flatten a function or module that already works — even pasted inline with nothing else to change.
---

# Simplifying code for clarity

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## The point

Cut complexity while keeping behaviour exactly as it was. Fewer lines
is not the goal; code that is easier to read, understand, change and
debug is. Every simplification faces one test: would a new team member
grasp this faster than the original?

## When it helps

- A feature works and tests pass, but the implementation feels heavier
  than it needs to be
- Review flags readability or complexity problems
- Deeply nested logic, long functions, unclear names
- Code written under time pressure needs refactoring
- Related logic scattered across files needs consolidating
- A merge introduced duplication or inconsistency

**When to leave it alone:**

- The code is already clean — never simplify for its own sake
- You do not yet understand what it does — comprehension comes first
- It is performance-critical and the "simpler" version would be
  measurably slower
- The module is about to be rewritten anyway — simplifying throwaway
  code wastes effort

## Five principles

### 1. Behaviour stays identical

Change how the code expresses itself, never what it does. Inputs,
outputs, side effects, error behaviour and edge cases all remain the
same. Unsure a simplification preserves behaviour? Do not make it.

```
ASK BEFORE EVERY CHANGE:
→ Same output for every input?
→ Same error behaviour?
→ Same side effects, in the same order?
→ Every existing test still passing, unmodified?
```

### 2. Follow the project's conventions

Simplifying means making code more consistent with its codebase, not
imposing outside taste. Before starting:

```
1. Read CLAUDE.md / project conventions
2. Study how neighbouring code handles similar patterns
3. Match the project's style for:
   - Import ordering and module system
   - Function declaration style
   - Naming conventions
   - Error handling patterns
   - Depth of type annotation
```

A simplification that breaks project consistency is not simplification;
it is churn.

### 3. Clarity beats cleverness

Explicit beats compact whenever the compact form makes a reader pause
to parse it.

```typescript
// UNCLEAR: dense ternary chain
const label = isNew ? 'New' : isUpdated ? 'Updated' : isArchived ? 'Archived' : 'Active';

// CLEAR: readable mapping
function getStatusLabel(item: Item): string {
  if (item.isNew) return 'New';
  if (item.isUpdated) return 'Updated';
  if (item.isArchived) return 'Archived';
  return 'Active';
}
```

```typescript
// UNCLEAR: chained reduce with inline logic
const result = items.reduce((acc, item) => ({
  ...acc,
  [item.id]: { ...acc[item.id], count: (acc[item.id]?.count ?? 0) + 1 }
}), {});

// CLEAR: a named intermediate step
const countById = new Map<string, number>();
for (const item of items) {
  countById.set(item.id, (countById.get(item.id) ?? 0) + 1);
}
```

### 4. Keep the balance

Over-simplification is simplification's own failure mode:

- **Inlining too aggressively** — deleting a helper that named a
  concept makes the call site harder to read
- **Merging unrelated logic** — two simple functions fused into one
  complex function is not simpler
- **Removing "unnecessary" abstraction** — some abstractions exist for
  extensibility or testability, not complexity
- **Chasing line count** — comprehension speed is the goal, not fewer
  lines

### 5. Stay inside what changed

Default to recently modified code. Drive-by refactors of unrelated code
wait until someone explicitly broadens the scope; unscoped
simplification adds diff noise and risks regressions nobody asked for.

## The process

### Step 1: Understand before touching (Chesterton's Fence)

Before changing or removing anything, learn why it exists. A fence
across a road whose purpose you do not understand does not get torn
down; first find the reason, then judge whether it still applies.

```
BEFORE SIMPLIFYING, ANSWER:
- What is this code responsible for?
- What calls it, and what does it call?
- Edge cases and error paths?
- Do tests define the expected behaviour?
- Why might it be written this way? Performance? A platform
  constraint? History?
- What does git blame say about the original context?
```

Cannot answer these? Not ready. Read more context first.

### Step 2: Spot the opportunities

Each pattern below is a concrete signal, not a vague smell.

**Structural complexity:**

| Pattern | Signal | Simplification |
|---|---|---|
| Deep nesting (3+ levels) | Control flow hard to follow | Guard clauses or helper functions |
| Long functions (50+ lines) | Several responsibilities | Split into focused, well-named functions |
| Nested ternaries | Needs a mental stack to parse | if/else chains, switch, or lookup objects |
| Boolean parameter flags | `doThing(true, false, true)` | Options objects or separate functions |
| Repeated conditionals | The same `if` in several places | A well-named predicate function |

**Naming and readability:**

| Pattern | Signal | Simplification |
|---|---|---|
| Generic names | `data`, `result`, `temp`, `val`, `item` | Name the content: `userProfile`, `validationErrors` |
| Abbreviated names | `usr`, `cfg`, `btn`, `evt` | Full words, unless universal (`id`, `url`, `api`) |
| Misleading names | A `get` that also mutates | Rename to match actual behaviour |
| Comments explaining "what" | `// increment counter` over `count++` | Delete; the code already says it |
| Comments explaining "why" | `// Retry because the API is flaky under load` | Keep; they carry intent code cannot express |

**Redundancy:**

| Pattern | Signal | Simplification |
|---|---|---|
| Duplicated logic | The same 5+ lines in several places | Extract a shared function |
| Dead code | Unreachable branches, unused variables, commented-out blocks | Remove, once confirmed truly dead |
| Pointless abstraction | A wrapper adding no value | Inline it; call the underlying function directly |
| Over-engineered patterns | Factory-for-a-factory, strategy-with-one-strategy | The simple direct approach |
| Redundant type assertions | Casting to an already-inferred type | Drop the assertion |

### Step 3: Change incrementally

One simplification at a time, tests after each. **Refactoring ships
separately from features and bug fixes** — a PR doing both is two PRs.

```
FOR EACH SIMPLIFICATION:
1. Make the change
2. Run the test suite
3. Pass → commit, or move to the next simplification
4. Fail → revert and reconsider
```

Never batch several simplifications into one untested change; when
something breaks you must know which one did it.

**The Rule of 500:** a refactoring touching more than 500 lines calls
for automation — codemods, sed scripts, AST transforms — rather than
hand edits, which at that scale are error-prone and exhausting to
review.

### Step 4: Judge the result

Step back and assess the whole:

```
COMPARE BEFORE AND AFTER:
- Genuinely easier to understand?
- Any new patterns inconsistent with the codebase?
- Diff clean and reviewable?
- Would a teammate approve this?
```

If the "simplified" version is harder to understand or review, revert.
Not every attempt succeeds.

## Per-language notes

### TypeScript / JavaScript

```typescript
// SIMPLIFY: unnecessary async wrapper
// Before
async function getUser(id: string): Promise<User> {
  return await userService.findById(id);
}
// After
function getUser(id: string): Promise<User> {
  return userService.findById(id);
}

// SIMPLIFY: verbose conditional assignment
// Before
let displayName: string;
if (user.nickname) {
  displayName = user.nickname;
} else {
  displayName = user.fullName;
}
// After
const displayName = user.nickname || user.fullName;

// SIMPLIFY: manual array building
// Before
const activeUsers: User[] = [];
for (const user of users) {
  if (user.isActive) {
    activeUsers.push(user);
  }
}
// After
const activeUsers = users.filter((user) => user.isActive);

// SIMPLIFY: redundant boolean return
// Before
function isValid(input: string): boolean {
  if (input.length > 0 && input.length < 100) {
    return true;
  }
  return false;
}
// After
function isValid(input: string): boolean {
  return input.length > 0 && input.length < 100;
}
```

### Python

```python
# SIMPLIFY: verbose dictionary building
# Before
result = {}
for item in items:
    result[item.id] = item.name
# After
result = {item.id: item.name for item in items}

# SIMPLIFY: nested conditionals become early returns
# Before
def process(data):
    if data is not None:
        if data.is_valid():
            if data.has_permission():
                return do_work(data)
            else:
                raise PermissionError("No permission")
        else:
            raise ValueError("Invalid data")
    else:
        raise TypeError("Data is None")
# After
def process(data):
    if data is None:
        raise TypeError("Data is None")
    if not data.is_valid():
        raise ValueError("Invalid data")
    if not data.has_permission():
        raise PermissionError("No permission")
    return do_work(data)
```

### React / JSX

```tsx
// SIMPLIFY: verbose conditional rendering
// Before
function UserBadge({ user }: Props) {
  if (user.isAdmin) {
    return <Badge variant="admin">Admin</Badge>;
  } else {
    return <Badge variant="default">User</Badge>;
  }
}
// After
function UserBadge({ user }: Props) {
  const variant = user.isAdmin ? 'admin' : 'default';
  const label = user.isAdmin ? 'Admin' : 'User';
  return <Badge variant={variant}>{label}</Badge>;
}

// SIMPLIFY: prop drilling through intermediate components
// Before — would context or composition serve better? A judgement
// call: flag it, do not auto-refactor.
```

## Excuses that do not hold

| Excuse | Why it fails |
|---|---|
| "It works; leave it alone" | Hard-to-read working code is hard to fix when it breaks. Simplifying now pays off on every future change. |
| "Fewer lines is always simpler" | A one-line nested ternary is not simpler than five lines of if/else. Simplicity is comprehension speed, not line count. |
| "While I am here, I will tidy this unrelated code too" | Unscoped simplification makes noisy diffs and risks regressions in code nobody meant to change. Stay focused. |
| "The types make it self-documenting" | Types document structure, not intent. A well-named function explains *why* better than a signature explains *what*. |
| "This abstraction might help later" | Speculative abstractions are complexity without value. Remove now, re-add when needed. |
| "The original author must have had a reason" | Maybe — check git blame, apply Chesterton's Fence. But accumulated complexity often has no reason; it is residue from iterating under pressure. |
| "I will refactor while adding this feature" | Keep them separate. Mixed changes are harder to review, revert and understand in history. |

## Warning signs

- Simplification that needs test edits to pass — behaviour probably
  changed
- "Simplified" code longer and harder to follow than the original
- Renaming to personal taste rather than project conventions
- Error handling removed because it "makes the code cleaner"
- Simplifying code you do not fully understand
- Many simplifications batched into one large, hard-to-review commit
- Refactoring outside the current task's scope unasked

## Done means

- [ ] All existing tests pass unmodified
- [ ] Build succeeds with no new warnings
- [ ] Linter/formatter passes, no style regressions
- [ ] Each simplification is an incremental, reviewable change
- [ ] Diff is clean, with no unrelated changes mixed in
- [ ] Project conventions followed (checked against CLAUDE.md or
  equivalent)
- [ ] No error handling removed or weakened
- [ ] No dead code left behind — unused imports, unreachable branches
- [ ] A teammate or review agent would call it a net improvement
