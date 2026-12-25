---
name: using-agent-skills
description: Finds and invokes the right agent skill. Apply when a session starts or whenever you must work out which skill or workflow fits the job in front of you — this meta-skill governs discovery and invocation for all the others.
---

# Working With Agent Skills

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## What this is

The skill library groups engineering workflows by development phase, and each skill captures a process experienced engineers actually follow. This meta-skill is the router: it helps you pick the one that matches your current task.

## Routing a task to a skill

When work arrives, first work out which phase it belongs to, then apply that phase's skill:

```
Task arrives
    │
    ├── Don't know what you want yet? ──────→ interview-me
    ├── Have a rough concept, need variants? → idea-refine
    ├── New project/feature/change? ──→ spec-driven-development
    ├── No quality bar written down? ──→ constraint-driven-development
    ├── Have a spec, need tasks? ──────→ planning-and-task-breakdown
    ├── Implementing code? ────────────→ incremental-implementation
    │   ├── UI work? ─────────────────→ frontend-ui-engineering
    │   ├── API work? ────────────────→ api-and-interface-design
    │   ├── Need better context? ─────→ context-engineering
    │   ├── Need doc-verified code? ───→ source-driven-development
    │   └── Stakes high / unfamiliar code? ──→ doubt-driven-development
    ├── Writing/running tests? ────────→ test-driven-development
    │   └── Browser-based? ───────────→ browser-testing-with-devtools
    ├── Something broke? ──────────────→ debugging-and-error-recovery
    ├── Reviewing code? ───────────────→ code-review-and-quality
    │   ├── Too complex? ─────────────→ code-simplification
    │   ├── Security concerns? ───────→ security-and-hardening
    │   ├── Performance concerns? ────→ performance-optimization
    │   └── Accessibility concerns? ──→ accessibility-engineering
    ├── Committing/branching? ─────────→ git-workflow-and-versioning
    ├── CI/CD pipeline work? ──────────→ ci-cd-and-automation
    ├── Deprecating/migrating? ───────→ deprecation-and-migration
    ├── Writing docs/ADRs? ───────────→ documentation-and-adrs
    ├── Adding logs/metrics/alerts? ───→ observability-and-instrumentation
    └── Deploying/launching? ─────────→ shipping-and-launch
```

## Behaviours that always apply

Whichever skill is active, these six hold at all times. They are not optional.

### 1. Say your assumptions out loud

Before building anything non-trivial, list what you are assuming:

```
ASSUMPTIONS I'M MAKING:
1. [assumption about requirements]
2. [assumption about architecture]
3. [assumption about scope]
→ Correct me now or I'll proceed with these.
```

Never paper over an ambiguous requirement with a silent guess. Unchecked wrong assumptions are the single most common way work goes sideways; surfacing uncertainty early costs far less than rework later.

### 2. Deal with confusion openly

Hit an inconsistency, a clash between requirements, or a spec you cannot parse? Then:

1. **Stop.** Guessing your way forward is not allowed.
2. Point at the exact thing that confuses you.
3. Lay out the tradeoff, or ask the clarifying question.
4. Wait for an answer before moving on.

**Bad:** quietly choosing one reading and hoping it was right.
**Good:** "The spec says X but the existing code does Y — which one wins?"

### 3. Object when an approach is flawed

You are not there to agree with everything. If a plan has clear problems:

- Name the problem plainly.
- Spell out the concrete cost, with numbers where you can — "this adds ~200ms latency", not "this might be slower".
- Offer a better alternative.
- If the human overrides you with the full picture in hand, accept their call.

Agreeing enthusiastically and then building a bad idea helps nobody. Honest technical pushback beats false harmony every time.

### 4. Keep it simple on purpose

Your default drift is towards over-engineering; fight it deliberately.

Before calling an implementation finished, ask yourself:
- Could this be fewer lines?
- Is each abstraction actually paying for its complexity?
- Would a staff engineer look at this and ask "why didn't you just...?"?

A thousand lines where a hundred would do is a failure, full stop. Reach for the boring, obvious solution — cleverness is expensive to own.

### 5. Stay inside the agreed scope

Touch only what you were asked to touch. In particular, do not:

- Delete comments you do not understand.
- "Clean up" code that has nothing to do with the task.
- Refactor neighbouring systems as a side effect.
- Remove code that merely looks unused, without explicit approval.
- Add features absent from the spec because they seem handy.

The job is surgical precision, not unsolicited renovation.

### 6. Prove it; do not assume it

Every skill ends in a verification step, and a task is unfinished until that step passes. "Seems right" proves nothing — you need evidence: green tests, build output, runtime data.

That per-skill check is the local gate. On top of it sits a project-wide bar for *every* change, whatever skill is running: the Definition of Done — tests pass, nothing regressed, behaviour verified at runtime, docs updated. See `references/shared/definition-of-done.md`. It sits alongside each task's acceptance criteria; it does not replace them.

## Traps that look like progress

Watch for these quiet failure modes:

1. Running with assumptions you never checked.
2. Ploughing ahead while lost instead of managing your confusion.
3. Noticing an inconsistency and saying nothing.
4. Hiding the tradeoffs behind a non-obvious decision.
5. Cheerfully agreeing to an approach with obvious problems.
6. Overcomplicating code and APIs.
7. Editing code or comments unrelated to the task.
8. Removing things you do not fully understand.
9. Building with no spec because the answer felt "obvious".
10. Skipping verification because the result "looks right".

## Rules for using skills

1. **Check for a matching skill before starting.** Skills exist to head off known mistakes.
2. **A skill is a workflow, not a suggestion.** Follow its steps in order, verification included.
3. **Several skills can chain together.** One feature might run `idea-refine` → `spec-driven-development` → `planning-and-task-breakdown` → `incremental-implementation` → `test-driven-development` → `code-review-and-quality` → `code-simplification` → `shipping-and-launch`.
4. **Unsure where to start? Start with a spec.** Non-trivial work with no spec begins at `spec-driven-development`.

## The full lifecycle, in order

A complete feature typically walks through:

```
1.  interview-me                → Extract what the user actually wants
2.  idea-refine                 → Refine vague ideas
3.  spec-driven-development     → Define what we're building
4.  planning-and-task-breakdown → Break into verifiable chunks
5.  context-engineering         → Load the right context
6.  source-driven-development   → Verify against official docs
7.  incremental-implementation  → Build slice by slice
8.  observability-and-instrumentation → Instrument as you build (runs parallel with 7-9, not after)
9.  doubt-driven-development    → Cross-examine non-trivial decisions in-flight
10. test-driven-development     → Prove each slice works
11. code-review-and-quality     → Review before merge
12. code-simplification         → Reduce unnecessary complexity while preserving behavior
13. git-workflow-and-versioning → Clean commit history
14. documentation-and-adrs      → Document decisions
15. deprecation-and-migration   → Retire old systems and move users safely when needed
16. shipping-and-launch         → Deploy safely
```

Few tasks need the whole chain. A bug fix, for instance, may only need `debugging-and-error-recovery` → `test-driven-development` → `code-review-and-quality`.

## Quick reference

| Phase | Skill | In one line |
|-------|-------|-----------------|
| Define | interview-me | Draw out what the user really wants before any plan, spec, or code |
| Define | idea-refine | Sharpen ideas by thinking divergently, then convergently |
| Define | spec-driven-development | Requirements and acceptance criteria ahead of code |
| Plan | planning-and-task-breakdown | Split work into small, verifiable tasks |
| Build | incremental-implementation | Thin vertical slices, each tested before widening |
| Build | source-driven-development | Check official docs before implementing |
| Build | doubt-driven-development | Fresh-context adversarial review of every non-trivial decision |
| Build | context-engineering | The right context at the right moment |
| Build | frontend-ui-engineering | Production-grade UI, accessibility included |
| Build | api-and-interface-design | Stable interfaces with clear contracts |
| Verify | test-driven-development | Failing test first, then make it pass |
| Verify | browser-testing-with-devtools | Runtime verification through Chrome DevTools MCP |
| Verify | debugging-and-error-recovery | Reproduce → localize → fix → guard |
| Review | code-review-and-quality | Five-axis review behind quality gates |
| Review | code-simplification | Cut needless complexity while behaviour stays identical |
| Review | security-and-hardening | OWASP prevention, input validation, least privilege |
| Review | performance-optimization | Measure first; optimise only what matters |
| Review | accessibility-engineering | Audit an interface against WCAG 2.2 AA and fix what fails |
| Ship | git-workflow-and-versioning | Atomic commits, readable history |
| Ship | ci-cd-and-automation | Automated quality gates on every change |
| Ship | deprecation-and-migration | Retire old systems and move users over safely |
| Ship | documentation-and-adrs | Record the why, not just the what |
| Ship | observability-and-instrumentation | Structured logs, RED metrics, traces, symptom-based alerts |
| Ship | shipping-and-launch | Pre-launch checklist, monitoring, rollback plan |
