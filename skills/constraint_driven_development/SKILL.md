---
name: constraint-driven-development
description: Writing a project's quality bar down as a contract, and stopping agents quietly lowering it. Interviews the user on which dimensions matter, offers sane default thresholds when they have no number in mind, records everything in CONSTRAINTS.md, and watches diffs for a weakened bar — new @ts-ignore or eslint-disable suppressions, skipped or deleted tests, stripped assertions, unimplemented stubs, thresholds edited down. Use when no quality bar is written down, when someone says "set up constraints" or "define our standards", when dimensions like accessibility, web performance or coverage should become enforced constraints, when an agent keeps silencing checks or skipping tests to reach green, when a coverage or performance threshold is needed and nobody knows what number to pick, or when an agent writes more code than anyone will read.
---

# Constraint-driven development

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## Why a written bar

Companion skills describe what good looks like: five review axes in
`code-review-and-quality`, a cycle in `test-driven-development`, a
threat list in `security-and-hardening`. All of it is prose an agent
may or may not follow, and none of it survives the session.

This skill produces something else: a written record of **this
project's** bar, with numbers, outliving the conversation and checkable
mechanically.

The reason is volume. When you wrote the code, reading it told you
whether it was any good. An agent writes more in an afternoon than you
will read that week, so judgement moves out of your head into checks
running around the loop. Those checks must exist, carry numbers you
actually chose, and fire close enough to the work that the agent fixes
its own output.

Spec-driven development says what to build. Test-driven development
proves it works. Constraint-driven development defines "good enough to
ship" before anyone argues about it in a pull request.

## When to apply it

- A project or significant feature starts with no quality bar written
  down
- Someone asks to "set up constraints", "add quality gates", "define
  our standards" or "stop the agent shipping junk"
- An agent produces volume nobody reads line by line
- CI has checks, but nobody can say which block a merge and which are
  decoration
- Coverage, performance or accessibility numbers get argued per-PR
  instead of decided once
- `/build auto` or any autonomous loop is about to run, with only a
  test suite the agent also wrote standing between it and main

**When not to:**

- `CONSTRAINTS.md` already exists and is not changing — read and follow
  it instead
- One-off scripts, spikes, throwaway prototypes
- A code review right now (`code-review-and-quality`) or a CI pipeline
  built (`ci-cd-and-automation`)
- Pre-product-market-fit code with a two-week expected lifetime — the
  floor below is still worth it; the rest is not

## Loading constraints

The interview needs a live user. **Never run it non-interactively**
(CI, `/loop`, autonomous runs). Constraints missing in such a context
means applying the Floor below, noting that you did, and flagging the
rest for a human.

## The process

### Step 1: Detect before asking

Never ask what you can read. Gather first:

| What | Where |
|---|---|
| Language and stack | `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml` |
| Test runner | dev dependencies, `test` script, existing test files |
| Existing linters | `eslint.config.*`, `biome.json`, `.ruff.toml` |
| Coverage today | `coverage/` output, or run the suite once |
| CI | `.github/workflows/`, `.gitlab-ci.yml` |
| Agent harness | `.claude/`, `.codex/`, `AGENTS.md` |

Report findings in two lines, then ask only what remains.

### Step 2: Four questions, each with a default

Borrow the one-question-at-a-time discipline from `interview-me`, with
one change: every question carries a default, so "I don't know" is a
complete answer still producing a working config.

```
Q1: Beyond the floor, which of these should be enforced?
    (a) Test coverage on new code
    (b) Security scanning
    (c) Performance budgets
    (d) Accessibility
    (e) Architecture boundaries
GUESS: (a) and (b) — a test runner exists and user input is handled.
DEFAULT if unsure: (a) and (b).
State each pick's cost: (c) and (d) need a running URL, (e) needs a
rules file written.
```

```
Q2: A check fails mid-task — block, or warn?
GUESS: Block. Agents run unattended; an unread warning is just a warning.
DEFAULT if unsure: block on the floor, warn on the rest for two weeks.
```

```
Q3: Target numbers in mind, or measure today and hold that line?
GUESS: Measure. Most teams have no number, and invented ones get ignored.
DEFAULT if unsure: measure and hold. See "Ratchets" below.
```

```
Q4: Slowest tolerable check before the agent hands work back?
GUESS: About 90 seconds. Longer and it stops being run.
DEFAULT if unsure: 90 seconds at task end, unlimited in CI.
```

Stop at four. A twelve-question intake yields a config nobody
understands and a user who regrets starting.

### Step 3: Write CONSTRAINTS.md

One file at the repo root. Any agent on any harness can read it, and
changes to it surface in review where they belong.

```markdown
# Constraints

Last reviewed: <YYYY-MM-DD> by @<owner>

## Floor (always enforced, no setup required)

- No new suppression comments: `@ts-ignore`, `eslint-disable`, `# noqa`, `# type: ignore`
- No unimplemented stubs: `throw new Error("Not implemented")`, empty `catch {}`
- No skipped or deleted tests without a reason in the commit message
- No secrets in source
- This file does not get weakened to make a change pass

## Enforced with numbers

| Dimension | Rule | Checked by | Runs at |
|-----------|------|-----------|---------|
| Types | Zero type errors | `tsc --noEmit` | every edit |
| Lint | Zero errors from our config | `biome check` | every edit |
| Secrets | No secrets in source | `gitleaks dir . --redact` | every edit |
| Coverage | Changed lines ≥ 80% covered | `vitest run --coverage` + git diff | task end, CI |
| Security: code | Nothing at high or above | `npm run check:security` | CI |
| Security: deps | Nothing at high or above | `osv-scanner scan source -r .` | CI |
| Accessibility | Zero critical or serious | `npm run check:a11y` | preview deploy |
| Performance | LCP ≤ 2500ms, CLS ≤ 0.1 | `lighthouse $PREVIEW_URL --output=json` | preview deploy |

Every row names the command producing the verdict. A dimension with a
number and no command is an aspiration, not a constraint.

## Measured, not yet enforced

| Metric | Today | Direction |
|--------|-------|-----------|
| Project coverage | 62.4% | must not fall |
| Bundle size (main) | 184 kB | must not grow |

## Exceptions

| ID | Rule | Path | Reason | Owner | Expires |
|----|------|------|--------|-------|---------|
| W1 | `no-explicit-any` | `src/legacy/**` | Rewrite tracked in ENG-441 | @<owner> | <YYYY-MM-DD> |
```

Then add one line to `AGENTS.md` and `CLAUDE.md`:
`Read CONSTRAINTS.md before writing code. Do not weaken it to make a change pass.`

### Step 4: Install what each dimension needs

Choosing a dimension means installing something. Never leave a number
with no mechanism, and never invent a checker where a de facto one
exists — these tools are listed because their rule formats and
thresholds are what the ecosystem targets, so existing team config
keeps working.

| Dimension | Tool | Install | Run | Gate on |
|---|---|---|---|---|
| Types (TS) | tsc | already there | `tsc --noEmit` | any error |
| Types (Python) | mypy | `pip install mypy` | `mypy .` | any error |
| Lint | existing config | already there | `eslint .` / `biome check` / `ruff check` | any error |
| Coverage (JS) | test runner | Vitest: `npm i -D @vitest/coverage-v8`; Jest: already there | `vitest run --coverage` (or `jest --coverage`) | coverage of changed lines |
| Coverage (Python) | pytest-cov | `pip install pytest-cov` | `pytest --cov --cov-report=lcov` | same |
| Security: code | Semgrep | `pipx install semgrep` | `npm run check:security` (below) | high or critical, including legacy `ERROR` |
| Security: secrets | gitleaks | `brew install gitleaks` | `gitleaks dir . --redact --no-banner` | any finding |
| Security: dependencies | osv-scanner | `brew install osv-scanner` | `osv-scanner scan source -r .` | high or above |
| Performance: page | Lighthouse | `npm i -D lighthouse` | `lighthouse $URL --output=json --quiet` | LCP, CLS, performance score |
| Performance: bundle | size-limit | `npm i -D size-limit @size-limit/preset-app` (library: `@size-limit/preset-small-lib`) | `size-limit --json` | per-entry byte budget |
| Accessibility | axe-core | `npm i -D @axe-core/cli` | `npm run check:a11y` (below) | zero critical or serious |
| Architecture | dependency-cruiser | `npm i -D dependency-cruiser`, then `npx depcruise --init oneshot` | `depcruise src` | any `error` rule; set `no-circular` to `error`, since the generated config only warns |
| Assertion quality | Stryker | `npm i -D @stryker-mutator/core` | `stryker run --mutate <changed files>` | mutation score |

Five traps:

1. **`--redact` on gitleaks is not optional.** Without it the matched
   secret lands in the agent's transcript — how a leaked key ends up in
   a log, a summary or a commit message. Report rule and location,
   never the value.
2. **Lighthouse and axe need a URL.** They work only against a running
   app, so they belong in the runtime stage against a preview deploy or
   a local server started first. No URL to hit — a CLI, library or
   desktop app — means saying so and dropping the dimension rather
   than inventing an unrunnable check.
3. **Scope expensive checks to the diff.** Whole-repo
   `stryker run --mutate` takes hours and gets switched off; on touched
   files, under a minute. Semgrep likewise takes a path list.
4. **Coverage needs no second test run.** Read the lcov the suite
   already writes and intersect it with `git diff`. Running the suite
   twice for a number is the fastest way to make people hate this.
5. **Semgrep registry rules are free to run; check the licence before
   redistributing.** `opengrep` is a drop-in fork with the same rule
   format and JSON output if legal cares.

`semgrep scan` and `axe` can exit 0 despite findings; copy
[scripts/quality-gate.mjs](scripts/quality-gate.mjs) into the project's
`scripts/` to enforce these thresholds, keeping the scanner before `&&`
so a failed scan stops the command.

Wire each check into the project's own scripts, reproducible without an
agent:

```json
{
  "scripts": {
    "check:fast": "tsc --noEmit && eslint . && gitleaks dir . --redact --no-banner",
    "check:task": "npm run check:fast && vitest run --coverage",
    "check:security": "semgrep scan --config p/default --strict --json > semgrep-results.json && node scripts/quality-gate.mjs semgrep semgrep-results.json",
    "check:a11y": "axe \"$PREVIEW_URL\" --tags wcag2a,wcag2aa,wcag21aa --stdout > axe-results.json && node scripts/quality-gate.mjs axe axe-results.json",
    "check:full": "npm run check:task && npm run check:security && osv-scanner scan source -r ."
  }
}
```

The mapping matters more than the tools: `check:fast` after an edit,
`check:task` when the agent thinks it is done, `check:full` in CI.
`check:a11y` runs once the preview is reachable with `PREVIEW_URL` set
(POSIX shell syntax in the example).

Before calling any row enforced, run its actual CI command against a
known violation and a clean control: the violation must fail, the
control pass, scanner errors fail too. For severity thresholds, confirm
a below-threshold finding passes. This applies to every dimension,
coverage and Lighthouse included — generating a report does not enforce
the number in `CONSTRAINTS.md`.

Commands now live in two places: the `Checked by` column and these
scripts. `CONSTRAINTS.md` is canonical — it carries the reason beside
each command and shows up in review. Scripts are convenience wrappers
mirroring it, never a second source of truth; on drift, the file wins.

### Step 5: Wire checks to the lifecycle

The biggest mistake is running everything everywhere. A check that
stalls the agent gets switched off, and a switched-off gate is worse
than none, because the bar still looks like it exists.

| Phase | Command | What runs | Budget |
|---|---|---|---|
| BUILD | `/build` | Types, lint, secrets, the floor | under 5s, changed file only |
| VERIFY | `/test` | Related tests, coverage on changed lines | under 90s |
| REVIEW | `/review` | Everything, plus the guards below | minutes |
| SHIP | `/ship` | Direction checks, no regressions | CI |

Two rules keep this tolerable:

1. **Scope to the diff.** Check touched lines, not the whole repo.
   Changed-line coverage is a number the agent can move; project
   coverage is one it inherited.
2. **Cost decides placement.** Anything over a few seconds leaves the
   edit loop. Whole-repo mutation testing takes hours; on touched
   files, under a minute — the difference between a check people run
   and one they do not.

### Step 6: Guard the bar itself

Someone will object that agent-written code plus agent-written checks
proves nothing. Half right, and worth engineering around.

Agents rarely craft clever loopholes; they hit a red check and take the
cheapest road to green. Watch the diff at review time for five moves:

1. **The threshold moved.** A budget lowered, a severity dropped, a
   check removed from the fast stage. Compare `CONSTRAINTS.md` with its
   state at the branch point.
2. **A test got easier.** `.skip` added, a test file deleted,
   assertions pulled from surviving tests.
3. **A checker got silenced.** New `@ts-ignore` or `eslint-disable`.
   Four suppressions deserve special attention because they disable a
   check you rely on: `istanbul ignore` drops code from coverage
   instead of testing it, `Stryker disable` hides a surviving mutant,
   `nosemgrep` and `gitleaks:allow` do the same for security findings.
4. **Work is unfinished.** A throwing stub, an empty `catch` turning
   failure into silence, a `TODO` where the implementation belongs.
5. **An exception appeared.** A new Exceptions row nobody discussed.

None of this needs tooling beyond `git diff`. Tightening the bar should
be silent; loosening it, loud.

Unlike the numbered dimensions, the floor has no de facto tool, so an
agent asked to enforce it tends to write a checker from scratch — and
two agents write two different ones. A reference implementation of
these five checks ships with this skill in
[references/floor-guard.md](references/floor-guard.md) (diff-scoped,
exit `0`/`1`/`2`, patterns adaptable per ecosystem). Adapt that rather
than reinventing it, for the same reason every dimension names a de
facto tool: one mechanism across runs and stacks.

**Circularity varies.** Rank checks by one question: can the agent pass
by writing code that does not work?

- **External** — axe-core encodes WCAG, `osv-scanner` reads a
  vulnerability database, Lighthouse measures a real browser. The agent
  cannot argue with these.
- **Project** — your lint rules, your layer boundaries. A human owns
  the file.
- **Suite** — your own tests. Most useful, and the only genuinely
  circular kind.

A bar built entirely from the third kind is worth less than one holding
an outside opinion. Confirm at least one external constraint exists.

### Step 7: Ratchets, when there is no number

Set 80% coverage on a codebase at 62% and you get a permanently red
build, then a team trained to ignore red builds.

The alternative needs no decision: record where you are, then refuse to
get worse. It goes in "Measured, not yet enforced" with today's number
and a direction; checks compare against the recorded value, not an
aspiration. Improvement updates the number; a drop is the finding.

This also answers a fair objection about training. Models are rewarded
for passing tests, evaluable in seconds. Architectural rot appears over
months and never reaches the weights. A ratchet is the missing penalty,
written where the build can see it.

## Sane defaults

No opinion from the user? Use these, chosen so most codebases meet them
on day one.

| Constraint | Default | Why this number |
|---|---|---|
| Coverage of changed lines | ≥ 80% | Forces a test, still allows a config line |
| Project coverage | today's value, must not fall | No argument needed to adopt |
| Mutation score (if used) | ≥ 60% to start | Typical for a never-mutated suite; 80% is mature |
| Dependency vulnerabilities | nothing at high or above | Below that is mostly noise |
| LCP | ≤ 2500 ms | Core Web Vitals "good" threshold |
| CLS | ≤ 0.1 | Same |
| Accessibility | zero critical or serious axe violations | Moderate and minor are often debatable |
| Exception lifetime | 90 days | Long enough to plan the fix, short enough to remember |
| Ratchet tolerance | 0.5% | Absorbs drift when an unrelated file moves the number |

State number and reason together. A threshold without rationale gets
deleted by the next person who hits it.

## Escalation path

Constraints bite at three levels. Start at the first.

1. **Written only.** `CONSTRAINTS.md` exists; agents read it. Free,
   catches honest mistakes, relies on compliance.
2. **Scripted.** An `npm run check` (or `make check`) running the fast
   checks, wired into the post-edit hook and CI. Deterministic, no new
   dependency.
3. **Tool-backed.** A dedicated runner handling diff scoping, budgets,
   ratchets and guard checks, once config outgrows a shell script. The
   floor-guard reference in
   [references/floor-guard.md](references/floor-guard.md) starts the
   guard-checks half.

Most projects stop at 2; move to 3 past roughly thirty lines of
check-running shell.

**A first run can be floor-only.** The floor guard is diff-only and
needs no installs, so day one can enforce the floor while numbered
dimensions arrive tool by tool, instead of standing up every checker
before the first commit is protected. Machine-wide security tools
(gitleaks, osv-scanner) may also run CI-only to keep laptops clean;
declare each dimension's venue in the `Runs at` column.

## Excuses that do not hold

| Excuse | Reality |
|---|---|
| "Constraints once the code settles" | Code settles around whatever was allowed while it moved |
| "The tests are the constraints" | Self-written tests prove self-agreement; they say nothing about new-code coverage, dependency risk or bundle growth |
| "We cannot hit 80% coverage" | Then do not set 80%. Set today's number and hold it |
| "This slows the agent down" | Only with slow checks in the fast loop — a placement error, not an argument against constraints |
| "I will remember our standards" | The agent will not, and it writes most of the code |
| "Constraints block shipping" | An exception with owner and date unblocks you; deleting the constraint unblocks everyone forever |

## Warning signs

Stop and reconsider on noticing:

- The interview ran past four questions, or produced a config the user
  cannot explain
- A budget the codebase fails today, with no plan to reach it
- A dimension in CONSTRAINTS.md with a number but no tool behind it
- A hand-rolled checker where a de facto one exists, ignoring existing
  team config
- Every constraint judged by the project's own suite, no external
  opinion
- `CONSTRAINTS.md` changed in the same commit as the failing feature
- An exception with no owner, or expiry over a year out
- The agent proposing a relaxed threshold instead of fixing code
- Slow checks in the edit loop, and someone passing `--no-verify`
- Nobody has opened `CONSTRAINTS.md` since it was written

## Done means

- [ ] `CONSTRAINTS.md` exists; every number carries a stated reason
- [ ] The floor is enforced and passes on the current codebase
  unchanged
- [ ] Every chosen dimension has a tool installed and a command that
  runs today
- [ ] Each constraint states where it runs; the fast stage stays under
  a few seconds
- [ ] At least one constraint is external, not judged by this project's
  tests
- [ ] Measured-only metrics record today's value and a direction
- [ ] Exceptions carry an owner and an expiry date
- [ ] `AGENTS.md` or `CLAUDE.md` points at the file
- [ ] A trial run on the current branch yields no failures the user
  disagrees with
- [ ] Each enforced command fails on a deliberate violation and scanner
  error, passes a clean control, and preserves the agreed severity
  threshold

## See also

- `interview-me` — the one-question-at-a-time discipline borrowed here
- `code-review-and-quality` — how to review; this skill decides what
  review enforces
- `ci-cd-and-automation` — the pipeline these constraints run in
- `test-driven-development` — the suite coverage and mutation
  constraints measure
- `security-and-hardening` — what the security dimension should contain
- `performance-optimization` — where the performance numbers come from
