---
name: code-review-and-quality
description: Reviewing code along several axes at once. Use before merging any change, when assessing code written by yourself, another agent or a human, and when quality needs judging across multiple dimensions before it reaches the main branch. Use when asked to review a diff or pull request, even one pasted inline that looks quick to judge from reading alone.
---

# Reviewing code across five axes

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## The idea

Review is multi-dimensional, with quality gates, and every change gets
one before merge — no exceptions. Five axes: correctness, readability,
architecture, security, performance.

**When to approve:** when the change definitely improves overall code
health, even if it is not perfect. Perfect code does not exist; steady
improvement is the goal. Do not block a change merely because you would
have written it differently. If it makes the codebase better and
follows the project's conventions, approve it.

## When to apply this

- Before merging any PR or change
- After finishing a feature implementation
- When another agent or model produced code you must evaluate
- When refactoring existing code
- After any bug fix — review the fix and its regression test together

## The five axes

### 1. Correctness

Does the code do what it claims?

- Does it match the spec or task requirements?
- Edge cases handled — null, empty, boundary values?
- Error paths handled, not just the happy path?
- Tests all passing, and actually testing the right things?
- Off-by-one errors, race conditions, inconsistent state anywhere?

### 2. Readability and simplicity

Could another engineer, or agent, follow this without the author
explaining it?

- Names descriptive and consistent with project conventions — no bare
  `temp`, `data`, `result` without context
- Control flow straightforward: no nested ternaries, no deep callbacks
- Code organised logically, related pieces grouped, module boundaries
  clear
- Any "clever" tricks that should be simplified away?
- **Could fewer lines do it?** A thousand lines where a hundred suffice
  is a failure
- **Are abstractions earning their complexity?** Do not generalise
  before the third use case
- Would a comment clarify non-obvious intent? (But never comment the
  obvious)
- Dead artifacts left behind: no-op variables (`_unused`),
  backwards-compat shims, `// removed` comments?
- **A new conditional bolted onto an unrelated flow?** That is a design
  smell, not a nit — push the logic into its own helper, state or
  policy instead of tangling an existing path
- **Repeated conditionals over the same shape?** They point at a missing
  model or dispatcher, and a "temporary" branch is usually permanent
  debt

### 3. Architecture

Does the change fit the system's design?

- Existing patterns followed, or a new one introduced — and if new, is
  it justified?
- Module boundaries still clean?
- Duplication that should be shared instead?
- Dependencies flowing the right way, with no cycles?
- Abstraction level right — neither over-engineered nor too coupled?
- **Does this refactor reduce complexity or just relocate it?** Count
  the concepts a reader must hold to follow the change. If the
  "cleaner" version leaves that count unchanged, it is not cleaner.
  Prefer restructurings where whole branches, modes or layers vanish
  over ones that re-centralise the same logic, and deleting an
  abstraction over polishing it.
- **Feature-specific logic leaking into a shared or general-purpose
  module?** Keep logic in its owning layer, reuse the canonical helper
  instead of a near-duplicate, and do not normalise architectural
  drift.
- **Type boundaries explicit?** Question gratuitous
  `any`/`unknown`/optional/casts and silent fallbacks papering over an
  unclear invariant — making the boundary explicit often simplifies the
  control flow around it.

### 4. Security

Detailed guidance lives in `security-and-hardening`. Does the change
open a vulnerability?

- User input validated and sanitised?
- Secrets kept out of code, logs and version control?
- Authentication and authorisation checked where needed?
- SQL parameterised, never string-concatenated?
- Outputs encoded against XSS?
- Dependencies from trusted sources, free of known vulnerabilities?
- Data from outside — APIs, logs, user content, config files — treated
  as untrusted?
- External data flows validated at system boundaries before use in
  logic or rendering?

### 5. Performance

Detailed profiling and optimisation live in `performance-optimization`.
Does the change create performance problems?

- N+1 query patterns?
- Unbounded loops or unconstrained fetching?
- Synchronous work that should be async?
- Needless re-renders in UI components?
- List endpoints missing pagination?
- Large objects created in hot paths?

## Naming the structural fix

Flagging a structural problem means proposing the move, not just the
problem; "this is complex" leaves the author guessing. Reach for a
named restructuring:

- **Replace a chain of conditionals** with a typed model or an explicit
  dispatcher.
- **Collapse duplicate branches** into one clearer flow.
- **Separate orchestration from business logic** so each reads on its
  own.
- **Move feature-specific logic** out of a shared module into the
  package that owns the concept.
- **Reuse the canonical helper** rather than a bespoke near-duplicate.
- **Make a type boundary explicit** so downstream branching disappears.
- **Delete a pass-through wrapper** that adds indirection without
  clarifying the API.
- **Extract a helper, or split a large file** into focused modules.

Prefer the remedy that removes moving pieces over one that spreads the
same complexity around.

## Sizing changes

Small, focused changes review faster, merge faster and deploy more
safely. Aim for:

```
~100 lines changed   → good; reviewable in one sitting
~300 lines changed   → acceptable as a single logical change
~1000 lines changed  → too large; split it
```

**Watch file size, not only diff size.** A small diff can push a file
past a healthy boundary: roughly 1000 *total* lines in one file — a
different threshold from the ~1000 *changed* lines above — is a common
signal to inspect, not a hard cap. When a change materially grows an
already-large file, ask whether helpers, subcomponents or modules
should be extracted *first*, before piling more on. Decompose, then
add.

**One change** means a single self-contained modification addressing
one thing, tests included, leaving the system functional after
submission. One part of a feature, not the whole feature.

**Splitting an oversized change:**

| Strategy | How | When |
|---|---|---|
| **Stack** | Submit a small change, base the next on it | Sequential dependencies |
| **By file group** | Separate changes for groups needing different reviewers | Cross-cutting concerns |
| **Horizontal** | Shared code/stubs first, then consumers | Layered architecture |
| **Vertical** | Smaller full-stack slices of the feature | Feature work |

**Large is fine** for complete file deletions and automated refactoring
where the reviewer verifies intent rather than every line.

**Refactoring and feature work stay separate.** A change doing both is
two changes; submit them apart. Small cleanups like renaming a variable
may ride along at the reviewer's discretion.

## Describing changes

Every change needs a description that stands alone in version-control
history.

**First line:** short, imperative, standalone. "Delete the FizzBuzz
RPC", not "Deleting the FizzBuzz RPC." Someone searching history should
understand the change without opening the diff.

**Body:** what is changing and why — context, decisions and reasoning
the code itself does not show. Link bug numbers, benchmark results or
design docs where relevant, and acknowledge shortcomings in the
approach when they exist.

**Anti-patterns:** "Fix bug," "Fix build," "Add patch," "Moving code
from A to B," "Phase 1," "Add convenience functions."

## Running the review

### Step 1: Understand the context

Intent before code:

```
- What is this change trying to accomplish?
- What spec or task does it implement?
- What behaviour change is expected?
```

### Step 2: Tests first

Tests reveal intent and coverage:

```
- Do tests exist for the change?
- Do they test behaviour rather than implementation details?
- Are edge cases covered?
- Are test names descriptive?
- Would they catch a regression if the code changed?
```

Answer that last question by experiment, not by reading. Invert one
condition the change adds — drop a negation, swap `&&` for `||` — run
the suite, then restore the file from a copy. A mutation that stays
green is itself a finding: name the missing test case. For a
project-wide mutation score, see `constraint-driven-development`.

### Step 3: The implementation

Walk the code with the five axes in mind:

```
For each file changed:
1. Correctness: does this do what the test says it should?
2. Readability: can I understand it without help?
3. Architecture: does it fit the system?
4. Security: any vulnerabilities?
5. Performance: any bottlenecks?
```

### Step 4: Categorise findings

Before reporting a finding, check it against the callers, guards and
tests reaching the changed code, and drop it if they rule it out.
Defects already present in the base get labelled separately from
regressions this change introduces. Zero findings is a valid result;
never invent one.

Label every comment with severity, so the author knows what is
required and what is optional:

| Prefix | Meaning | Author action |
|---|---|---|
| *(none)* | Required change | Address before merge |
| **Critical:** | Blocks merge | Security vulnerability, data loss, broken functionality |
| **Nit:** | Minor, optional | May ignore — formatting, style preferences |
| **Optional:** / **Consider:** | Suggestion | Worth considering, not required |
| **FYI** | Informational only | No action — context for later |

This stops authors treating all feedback as mandatory and burning time
on optional suggestions.

**Lead with what matters.** Order by leverage: correctness and security
first, then structural regressions and missed simplifications, then the
rest. Never bury a real issue under cosmetic nits — a few
high-conviction comments beat a long list. One structural problem plus
ten nits means the structural problem *is* the review.

### Step 5: Verify the verification

Check the author's verification story:

```
- What tests were run?
- Did the build pass?
- Was the change tested manually?
- Screenshots for UI changes?
- A before/after comparison?
```

Before running tests or probes yourself, confirm the checkout is clean
and on the reviewed ref — `git status --short` empty,
`git rev-parse HEAD` matching the PR head — and name that ref in the
review. A working copy can hold uncommitted edits from another session,
so evidence from it may describe code that is not in the change at all.

## Reviewing with several models

Different models catch different things, so split the perspectives:

```
Model A writes the code
    │
    ▼
Model B reviews for correctness and architecture
    │
    ▼
Model A addresses the feedback
    │
    ▼
Human makes the final call
```

Blind spots differ between models, which is exactly the value here.

**A prompt for the review agent:**

```
Review this code change for correctness, security, and adherence to
our project conventions. The spec says [X]. The change should [Y].
Flag any issues as Critical, Required, Optional, or Nit.
```

## Dead-code hygiene

After any refactoring or implementation change, hunt for orphaned code:

1. Identify what is now unreachable or unused
2. List it explicitly
3. **Ask before deleting:** "Should I remove these now-unused elements:
   [list]?"

Dead code left lying around confuses future readers and agents alike —
but never silently delete what you are unsure about. In doubt, ask.

```
DEAD CODE IDENTIFIED:
- formatLegacyDate() in src/utils/date.ts — replaced by formatDate()
- OldTaskCard component in src/components/ — replaced by TaskCard
- LEGACY_API_URL constant in src/config.ts — no remaining references
→ Safe to remove these?
```

## Review speed

Slow reviews block whole teams. Context-switching to review costs less
than the waiting imposed on everyone else.

- **One business day** is the maximum response time, not the target
- **Ideally**, respond shortly after the request arrives unless deep in
  focused coding; a typical change should manage several review rounds
  in a single day
- **Fast individual responses** matter more than a quick final
  approval — quick feedback cuts frustration even across many rounds
- **Large changes:** ask the author to split rather than reviewing one
  massive changeset

## Settling disagreements

Resolve review disputes in this order:

1. **Technical facts and data** beat opinions and preferences
2. **Style guides** are the final word on style
3. **Software design** is judged on engineering principles, not
   personal taste
4. **Codebase consistency** is acceptable while it does not degrade
   overall health

**Never accept "I'll clean it up later."** Deferred cleanup rarely
happens. Require it before submission unless there is a genuine
emergency; if surrounding issues cannot be handled in this change,
require a bug filed and self-assigned.

## Honesty in review

Whoever wrote the code — you, another agent, a human:

- **No rubber-stamping.** "LGTM" with no evidence of review helps
  nobody.
- **No softening real issues.** Calling a production-bound bug "a minor
  concern" is dishonest.
- **Quantify where possible.** "This N+1 query adds ~50ms per list
  item" beats "this could be slow."
- **Push back on clearly flawed approaches.** Sycophancy is a review
  failure mode; state the problem directly and propose alternatives.
- **Accept being overridden gracefully.** An author with full context
  who disagrees gets deference. Comment on code, not people — reframe
  personal critiques onto the code itself.

## Dependency discipline

Reviewing code includes reviewing its dependencies.

**Before adding one:**

1. Does the existing stack already solve this? (Often it does.)
2. How large is it? Check the bundle impact.
3. Is it actively maintained? Last commit, open issues.
4. Known vulnerabilities? Run `npm audit`.
5. What licence? It must be compatible with the project.

**Rule:** standard library and existing utilities beat new
dependencies. Every dependency is a liability.

**Upgrading** is a code change like any other, and the riskiest
upgrades merge in bulk under a message like "bump deps". Same
discipline:

1. **Read the changelog, not just the version number.** Semver is a
   promise the maintainer may not have kept; a "patch" can carry
   behavioural change. For a major bump, read the migration notes and
   find what breaks.
2. **One dependency per change.** Upgrade and merge individually, or in
   small related groups. A bulk bump that breaks the build hides which
   package did it; a single-package change makes cause and revert
   obvious.
3. **Let tests decide.** Verification is a green suite before *and*
   after, not "it installed". Thin coverage around the dependency's
   behaviour is itself the finding — add a test first.
4. **Mind the transitive graph.** Most installed packages were never
   chosen directly. Review the lockfile diff, not only `package.json`;
   one direct bump can drag in dozens of indirect changes.
5. **Keep the lockfile honest.** Commit it, review its diff, never
   hand-edit it. The lockfile is what actually pins what ships.

Triaging `npm audit` findings and supply-chain risk (typosquatting,
compromised maintainers) belongs to `security-and-hardening`; this
section covers the upgrade *workflow*, that one the security verdict.

## The review checklist

```markdown
## Review: [PR/Change title]

### Context
- [ ] I understand what this change does and why

### Correctness
- [ ] Change matches spec/task requirements
- [ ] Edge cases handled
- [ ] Error paths handled
- [ ] Tests cover the change adequately

### Readability
- [ ] Names are clear and consistent
- [ ] Logic is straightforward
- [ ] No unnecessary complexity

### Architecture
- [ ] Follows existing patterns
- [ ] No unnecessary coupling or dependencies
- [ ] Appropriate abstraction level
- [ ] Refactors reduce complexity rather than relocate it
- [ ] No feature logic in shared modules; file stays within a healthy size

### Security
- [ ] No secrets in code
- [ ] Input validated at boundaries
- [ ] No injection vulnerabilities
- [ ] Auth checks in place
- [ ] External data sources treated as untrusted

### Performance
- [ ] No N+1 patterns
- [ ] No unbounded operations
- [ ] Pagination on list endpoints

### Verification
- [ ] Tests pass
- [ ] Build succeeds
- [ ] Manual verification done (if applicable)

### Verdict
- [ ] **Approve** — ready to merge
- [ ] **Request changes** — issues must be addressed
```

## See also

- Choosing parseable, non-interactive static-analysis commands:
  `references/shared/agent-first-clis.md`
- Detailed security review guidance:
  `references/shared/security-checklist.md`
- Performance review checks:
  `references/shared/performance-checklist.md`

## Excuses that do not hold

| Excuse | Why it fails |
|---|---|
| "It works, that is good enough" | Working code that is unreadable, insecure or architecturally wrong creates compounding debt. |
| "I wrote it, so I know it is correct" | Authors are blind to their own assumptions; every change benefits from another pair of eyes. |
| "We will clean it up later" | Later never comes. The review is the quality gate — require cleanup before merge, not after. |
| "AI-generated code is probably fine" | AI code needs more scrutiny, not less: confident and plausible even when wrong. |
| "The tests pass, so it is good" | Tests are necessary, not sufficient; they miss architecture, security and readability problems. |
| "The refactor makes it cleaner" | Relocating complexity is not reducing it. Same concept count means the structure did not improve — look for the version where branches disappear. |
| "It is only a small addition to this file" | Small diffs still push files past a healthy size and bolt branches onto unrelated flows. Judge the resulting structure, not the diff size. |
| "It is just a version bump" | A bump is a behaviour change you did not write. Read the changelog; semver guarantees no freedom from breakage. |
| "Upgrading everything in one PR saves time" | A bulk bump that breaks the build hides the culprit. One dependency per change keeps cause and revert clean. |

## Warning signs

- PRs merged with no review at all
- Review that only checks tests pass, ignoring the other axes
- "LGTM" with no evidence of an actual review
- Security-sensitive changes without a security-focused review
- Large PRs waved through as "too big to review properly" — split them
- Bug-fix PRs with no regression tests
- Comments without severity labels, leaving required versus optional
  unclear
- "I'll fix it later" accepted — it never happens
- A refactor moving code around without reducing the concepts a reader
  must hold
- A change growing an already-large file instead of decomposing it
- New conditionals scattered into unrelated paths — a missing
  abstraction
- A bespoke helper duplicating a canonical one, or feature logic in a
  shared module
- A bulk "bump dependencies" PR with no changelog review and no
  per-package isolation
- A lockfile change hand-edited, uncommitted, or merged without its
  diff being reviewed

## Done means

- [ ] Every Critical issue resolved
- [ ] Every Required (no-prefix) change resolved, or explicitly
  deferred with justification
- [ ] Tests pass
- [ ] Build succeeds
- [ ] The verification story is documented: what changed, how it was
  verified
- [ ] Dependency upgrades reviewed against their changelog, isolated
  per package, verified by a green suite, lockfile diff reviewed

**Presumptive blockers:** surface each of these and propose the simpler
design, escalating to Required only when the change actively worsens
structure — a refactor relocating complexity instead of reducing it; a
change pushing a file past the size boundary with no decomposition;
feature logic added to a shared module; a near-duplicate of an existing
canonical helper; a silent fallback hiding an unclear invariant.
