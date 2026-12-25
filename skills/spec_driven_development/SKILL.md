---
name: spec-driven-development
description: Write the specification before the code. Use at the start of a project, feature, or significant change with no spec yet; when drafting a PRD or requirements doc; when requirements are vague; when one requirement bundles several independently testable capabilities needing a capability map first; and when evolving a shipped spec — scoping V1, deferring to V2, or speccing a follow-up.
---

# Spec First, Then Code

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## The idea

Before coding, write what is being built, why, and how you will know it is finished. That document is the shared source of truth between you and the human engineer. Skipping it means guessing, and guessing in code is expensive to undo.

## When to bother

- A new project or feature is starting
- Requirements are ambiguous or incomplete
- The change spans multiple files or modules
- An architectural decision is about to be made
- Implementation would take more than about 30 minutes

**Skip it for:** single-line fixes, typos, and unambiguous self-contained changes.

## A gated workflow

Four phases, preceded by a scope check (Phase 0) that activates only when one request bundles several independently testable capabilities. Never advance before the human validates the current phase.

```
SPECIFY ──→ PLAN + TASKS ──→ IMPLEMENT
   │             │               │
   ▼             ▼               ▼
 Human         Human           Human
 reviews       reviews         reviews
```

### Phase 0 — Scope check

Most requests describe one capability and skip this phase entirely. Phase 0 exists for the exception and imposes no hierarchy on ordinary features.

**Decompose first when:**

- Distinct capabilities have their own consumers or data (identity, billing, notifications, reporting)
- Acceptance criteria cluster into groups that could ship and be verified separately
- One capability could be cut or replaced without rewriting the others' requirements

**Propose a capability map before any spec** — small and reviewable, a module table plus build order, not a project plan:

```markdown
# Capability Map: [Initiative Name]

| Module id | Responsibility | Depends on |
|---|---|---|
| identity | Accounts, sessions, SSO | — |
| billing | Plans, invoices, payments | identity |
| notifications | Email and webhook fan-out | identity |
| reporting | Usage dashboards | billing, notifications |

Build order: identity → billing, notifications → reporting
```

- **Stable module ids:** kebab-case, chosen once, never renamed mid-initiative. Specs, plans, and downstream commands select work by id instead of guessing which spec is active.
- **One-way dependencies, no cycles:** if two modules each need the other, they are one module.
- **Contracts at the boundary:** the map records that `billing` depends on `identity`; the contract itself belongs in the provider module's spec (see `api-and-interface-design`).

**The map is gated too:** the human reviews boundaries, dependency direction, and build order before any module spec is written. A wrong map is expensive; reviewing ten lines is not.

**Then recurse per module:** Specify → Plan → Tasks → Implement for each module in dependency order, each with its own spec scoped to its objective, boundaries, and success criteria. Save the map as `spec/capability-map.md` and specs beside it in `spec/` named by module id (`spec/SPEC-identity.md`, `spec/SPEC-billing.md`) — `/build` accepts specs under `spec/`, the root stays uncluttered, and the map, not filename guessing, indexes what exists.

### Phase 1 — Specify

Start from the high-level vision; ask clarifying questions until requirements are concrete.

**Surface assumptions immediately**, before writing spec content:

```
ASSUMPTIONS I'M MAKING:
1. This is a web application (not native mobile)
2. Authentication uses session-based cookies (not JWT)
3. The database is PostgreSQL (based on existing Prisma schema)
4. We're targeting modern browsers only (no IE11)
→ Correct me now or I'll proceed with these.
```

Never fill ambiguous requirements silently. The spec exists to surface misunderstandings before code exists, and unspoken assumptions are the most dangerous kind.

**Cover six core areas:**

1. **Objective** — what and why, who the user is, what success looks like.
2. **Commands** — full executable commands with flags, not tool names.
   ```
   Build: npm run build
   Test: npm test -- --coverage
   Lint: npm run lint -- --fix
   Dev: npm run dev
   ```
3. **Project Structure** — where source, tests, and docs belong.
   ```
   src/           → Application source code
   src/components → React components
   src/lib        → Shared utilities
   tests/         → Unit and integration tests
   e2e/           → End-to-end tests
   docs/          → Documentation
   ```
4. **Code Style** — one real snippet beats three paragraphs. Naming conventions, formatting rules, examples of good output.
5. **Testing Strategy** — framework, test locations, coverage expectations, which levels cover which concerns.
6. **Boundaries** — three tiers:
   - **Always do:** run tests before commits, follow naming conventions, validate inputs
   - **Ask first:** database schema changes, adding dependencies, changing CI config
   - **Never do:** commit secrets, edit vendor directories, remove failing tests without approval

**Spec template:**

```markdown
# Spec: [Project/Feature Name] — V[N]

## Objective
[What we're building and why. User stories or acceptance criteria.]

## Tech Stack
[Framework, language, key dependencies with versions]

## Commands
[Build, test, lint, dev — full commands]

## Project Structure
[Directory layout with descriptions]

## Code Style
[Example snippet + key conventions]

## Testing Strategy
[Framework, test locations, coverage requirements, test levels]

## Boundaries
- Always: [...]
- Ask first: [...]
- Never: [...]

## Success Criteria
[How we'll know this is done — specific, testable conditions]

## Out of Scope (Deferred)
[Ideas explicitly excluded from this version — the V2 backlog. One line each: what, and why it's deferred.]

## Open Questions
[Anything unresolved that needs human input]
```

**Existing spec tools:** if the project uses OpenSpec or another system, keep its artifact format and storage conventions instead of duplicating with `SPEC.md`. This skill owns clarification, content, and approval gates; the tool owns representation.

**Reframe vague requirements as success criteria:**

```
REQUIREMENT: "Make the dashboard faster"

REFRAMED SUCCESS CRITERIA:
- Dashboard LCP < 2.5s on 4G connection
- Initial data load completes in < 500ms
- No layout shift during load (CLS < 0.1)
→ Are these the right targets?
```

Concrete targets let you loop toward a goal instead of debating what "faster" meant.

**Stop after writing the spec (critical).** Once saved: summarize it, list Open Questions, ask the human to approve or request changes, then **end your turn immediately**. Do not start Phase 2, invoke `planning-and-task-breakdown`, or write code in that turn; planning begins only after approval in a later turn.

### Phase 2 — Plan

From the validated spec, generate a technical plan: major components and dependencies; implementation order; risks and mitigations; what runs in parallel versus sequentially; verification checkpoints between stages.

> `planning-and-task-breakdown` is canonical for dependency-graph and vertical-slicing mechanics; the above is a summary and that skill wins any divergence.
>
> **Output convention:** plan to `tasks/plan.md`, task list to the target that skill defines (default `tasks/todo.md`; some projects designate an external tracker). Create `tasks/` if needed — downstream commands like `/build` expect these defaults.

The plan must be reviewable: the human can say "yes, that approach" or "no, change X". Phases 2 and 3 share one review — present plan and tasks together, wait for approval before Phase 4.

### Phase 3 — Tasks

Break the plan into discrete tasks: each completable in one focused session, with explicit acceptance criteria and a verification step (test, build, manual check), ordered by dependency rather than perceived importance, touching no more than ~5 files.

> `planning-and-task-breakdown` is canonical for task sizing and ordering; this template is a lightweight inline form.

```markdown
- [ ] Task: [Description]
  - Acceptance: [What must be true when done]
  - Verify: [How to confirm — test command, build, manual check]
  - Files: [Which files will be touched]
```

### Phase 4 — Implement

Execute tasks one at a time following `skills/incremental-implementation/SKILL.md` (`incremental-implementation`) and `skills/test-driven-development/SKILL.md` (`test-driven-development`). Use `skills/context-engineering/SKILL.md` (`context-engineering`) to load the right spec sections and source files per step rather than flooding the agent with the whole spec.

## Keeping the spec alive

- **Decisions change:** update the spec first, then implement (e.g. a data-model change).
- **Scope changes:** reflect added or cut features in the spec.
- **Commit it** with the code.
- **Reference it in PRs**, linking the section each PR implements.

## Evolving specs: versions and follow-ups

A spec describes one version. New ideas and post-ship changes queue behind it instead of expanding it.

### Scope each version explicitly

Label the title with its version (`# Spec: Invoice Pipeline — V1`); bump it when a shipped delta folds back in, so the label always states which system version the spec describes and "that's a V2 idea" is an objective call.

During Specify, ideas that miss this version go under **Out of Scope (Deferred)** — captured, not lost. That makes the V1 boundary enforceable: anything outside the requirements is out during implementation, even written in the same file under Deferred. Mid-build ideas get parked there; re-scoping happens between versions.

### Follow-ups get a delta spec

After shipping, a new requirement — swapping storage, replacing a manual step with OCR, promoting a deferred item — gets its own small spec covering only what changes, not a hand-edit of the shipped one:

```markdown
# Spec Delta: [Change Name]

Status: proposed

## Objective
[The change and why. Which deferred item or new requirement this implements.]

## Current Behavior
[What exists today — link the relevant section of the original spec.]

## New Behavior
[What will be true after the change.]

## Success Criteria
[Specific, testable conditions — including what must NOT change.]

## Boundaries
[Only deltas from the original spec's boundaries; everything else inherits.]
```

Save it beside the original (`SPEC-postgres-migration.md` next to `SPEC.md`) and run the same gated workflow. `/build auto` accepts a root-level `SPEC-<change>.md` as a follow-up spec and treats it as a planning artifact in its clean-baseline check. One change per delta keeps each cycle small and reviewable.

After it ships, fold the outcome into the original spec and change the delta's line to `Status: implemented`. The original always describes the current system; deltas describe transitions.

## Excuses that do not hold up

| Excuse | Why it fails |
|---|---|
| "Too simple for a spec" | Simple work needs a short spec, not none; two lines of acceptance criteria suffice. |
| "I'll spec after coding" | That is documentation, not specification; the value is clarity before code. |
| "Specs slow us down" | Fifteen minutes of spec prevents hours of rework. |
| "Requirements will change anyway" | Hence a living document; a stale spec beats none. |
| "The user knows what they want" | Even clear requests hide assumptions the spec surfaces. |
| "Fold this good idea into the current spec" | Mid-build growth is how V1 slips; park it under Out of Scope (Deferred). |
| "Just edit the existing spec" | A shipped spec describes what exists; a delta keeps the change reviewable, and the original updates after shipping. |
| "Splitting one big feature is overhead" | Independently testable clusters in one spec force every task to reason over the whole contract; a ten-line map is cheaper. |
| "I'll decompose during planning" | Planning slices tasks within a spec; boundaries and build order must precede the spec. |

## Warning signs

- Coding with no written requirements
- "Should I just start building?" before "done" is defined
- Features implemented that no spec or task list mentions
- Undocumented architectural decisions
- Spec skipped because the build is "obvious"
- V1 growing mid-implementation as ideas are written straight in
- Shipped feature changed with no change spec because "it already has one"
- Spec written and plan/code started in the same turn
- One spec spanning several independently testable capabilities
- Boundaries or build order decided implicitly during implementation, no approved map

## Verification

Before implementation:

- [ ] All six core areas covered (delta specs cover only affected areas — at minimum objective, success criteria, boundary deltas — inheriting the rest)
- [ ] Human reviewed and approved the spec
- [ ] Turn ended after saving; approval came in a later turn
- [ ] Success criteria specific and testable
- [ ] Boundaries (Always / Ask First / Never) defined
- [ ] Spec saved to a file in the repository
- [ ] Cut ideas captured under Out of Scope (Deferred), not dropped or silently included
- [ ] Changes to shipped specs are delta specs referencing the original
- [ ] Bundled capabilities had an approved capability map (ids, direction, build order) before any module spec
- [ ] Every module spec traces to a module id in the approved map
