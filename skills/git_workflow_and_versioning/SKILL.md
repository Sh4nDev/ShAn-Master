---
name: git-workflow-and-versioning
description: Structures git workflow practices. Use for any code change — committing, branching, resolving conflicts, splitting uncommitted work in a messy tree into clean atomic commits, opening or reviewing a pull request, pushing to a remote, organizing parallel work streams, cutting a release, choosing a semantic version bump, tagging, or writing a changelog. Also when asked for a commit message or changelog entry, or to split a change into commits, even with the diff pasted inline and the message looking easy.
---

# Git Workflow and Versioning

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## The mindset

Git is the safety net: commits are save points, branches are sandboxes, history is documentation. With AI agents generating code at high speed, disciplined version control is what keeps changes manageable, reviewable, and reversible. This applies always — every code change flows through git.

## Trunk-based development (the recommended default)

Keep `main` always deployable, and work in short-lived feature branches that merge back within 1–3 days. Long-lived branches are hidden costs: they diverge, breed merge conflicts, and delay integration. DORA research consistently links trunk-based development with high-performing teams.

```
main ──●──●──●──●──●──●──●──●──●──  (always deployable)
        ╲      ╱  ╲    ╱
         ●──●─╱    ●──╱    ← short-lived feature branches (1-3 days)
```

Teams on gitflow or long-lived branches can still adopt the principles below (atomic commits, small changes, descriptive messages) — commit discipline matters more than the exact branching strategy.

- **Dev branches are costs.** Every day a branch lives, merge risk accumulates.
- **Release branches are acceptable** when a release must stabilize while main moves forward.
- **Feature flags beat long branches.** Deploy incomplete work behind flags rather than parking it on a branch for weeks.

## Core principles

### 1. Commit early, commit often

Every successful increment gets its own commit; never accumulate large uncommitted changes.

```
Implement slice → Test → Verify → Commit → Next slice
   — not —
Implement everything → Hope it works → Giant commit
```

Commits are save points: when the next change breaks something, the last known-good state is one revert away.

### 2. Atomic commits

One logical thing per commit:

```
# Good: each commit self-contained
a1b2c3d Add task creation endpoint with validation
d4e5f6g Add task creation form component
h7i8j9k Connect form to API and add loading state
m1n2o3p Add task creation tests (unit + integration)

# Bad: everything mixed together
x1y2z3a Add task feature, fix sidebar, update deps, refactor utils
```

### 3. Descriptive messages

Explain the *why*, not just the *what*:

```
# Good: intent is clear
feat: add email validation to registration endpoint

Prevents invalid email formats from reaching the database.
Uses Zod schema validation at the route handler level,
consistent with existing validation patterns in auth.ts.

# Bad: restates the obvious from the diff
update auth.ts
```

Format: `<type>: <short description>`, then an optional body explaining why. Types: `feat` (new feature), `fix` (bug fix), `refactor` (neither fix nor feature), `test`, `docs`, `chore` (tooling, dependencies, config).

### 4. Keep concerns separate

Formatting changes don't mix with behavior changes; refactors don't mix with features. Each kind gets its own commit, ideally its own PR:

```
git commit -m "refactor: extract validation logic to shared utility"
git commit -m "feat: add phone number validation to registration"
# not: "refactor validation and add phone number field"
```

A refactoring and a feature are two different changes — submit them separately so each stays easy to review, revert, and understand in history. Small cleanups (renaming a variable) may ride along in a feature commit at reviewer discretion.

### 5. Size your changes

Target ~100 lines per commit/PR; anything over ~1000 lines gets split (see the splitting strategies in `code-review-and-quality`).

```
~100 lines  → easy to review, easy to revert
~300 lines  → acceptable for a single logical change
~1000 lines → split into smaller changes
```

## Branching

One feature per branch, branched from `main` (or the team's default), merged within 1–3 days, deleted after merge. Incomplete features hide behind flags rather than long-lived branches.

```
main (always deployable)
  ├── feature/task-creation
  ├── feature/user-settings
  └── fix/duplicate-tasks
```

Naming: `feature/<short-description>`, `fix/<short-description>`, `chore/<short-description>`, `refactor/<short-description>`.

## Worktrees for parallel work

Git worktrees let multiple branches — and multiple agents — run simultaneously:

```bash
git worktree add -b feature/task-creation ../project-feature-a
git worktree add -b feature/user-settings ../project-feature-b
# Existing branch instead: git worktree add ../project-feature-a feature/task-creation

ls ../
  project/              ← main branch
  project-feature-a/    ← task-creation branch
  project-feature-b/    ← user-settings branch

git worktree remove ../project-feature-a   # when done and merged
```

Each directory carries its own branch, so there's no branch switching, agents don't interfere, a failed experiment costs one deleted worktree, and changes stay isolated until explicitly merged.

## The save-point pattern

```
Agent starts work
    ├── Makes a change
    │   ├── Test passes? → Commit → Continue
    │   └── Test fails? → Revert to last commit → Investigate
    ├── Makes another change
    │   ├── Test passes? → Commit → Continue
    │   └── Test fails? → Revert to last commit → Investigate
    └── Feature complete → All commits form a clean history
```

You never lose more than one increment: if an agent goes off the rails, `git reset --hard HEAD` returns to the last successful state.

## Change summaries

After any modification, summarize in a structured way — it eases review, documents scope discipline, and surfaces unintended changes:

```
CHANGES MADE:
- src/routes/tasks.ts: Added validation middleware to POST endpoint
- src/lib/validation.ts: Added TaskCreateSchema using Zod

THINGS I DIDN'T TOUCH (intentionally):
- src/routes/auth.ts: Has similar validation gap but out of scope
- src/middleware/error.ts: Error format could be improved (separate task)

POTENTIAL CONCERNS:
- The Zod schema is strict — rejects extra fields. Confirm this is desired.
- Added zod as a dependency (72KB gzipped) — already in package.json
```

Wrong assumptions get caught early, and reviewers get a clear map. The "DIDN'T TOUCH" section matters most: it proves scope discipline instead of an unsolicited renovation.

## Pre-commit hygiene

For machine-consumed status, diff, and history output, use the stable Git formats and safety boundary in `references/shared/agent-first-clis.md`.

Before every commit:

```bash
git diff --staged                                            # 1. what's about to be committed
git diff --staged -i -G'password|secret|api_key|token' --name-only   # 2. secrets check (names only; any output = review)
npm test                                                     # 3. tests
npm run lint                                                 # 4. linting
npx tsc --noEmit                                             # 5. type checking
```

Automate with git hooks:

```json
// package.json (lint-staged + husky)
{
  "lint-staged": {
    "*.{ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.{json,md}": ["prettier --write"]
  }
}
```

## Generated files

Commit generated files only when the project expects them (`package-lock.json`, Prisma migrations). Never commit build output (`dist/`, `.next/`), environment files (`.env`), or IDE config (`.vscode/settings.json` unless shared). Keep a `.gitignore` covering `node_modules/`, `dist/`, `.env`, `.env.local`, `*.pem`.

## Git as a debugging tool

```bash
git bisect start
git bisect bad HEAD
git bisect good <known-good-commit>
# Git checks out midpoints; run your test at each to narrow down

git log --oneline -20                 # recent changes
git diff HEAD~5..HEAD -- src/
git blame src/services/task.ts        # who last touched a line
git log --grep="validation" --oneline # search messages by keyword
```

## Releases and versioning

Commits are how *you* track change; a **version** is how *consumers* track it. Once anything depends on your code — another team, a published package, a deployed client — "latest on main" stops answering "what am I running, and is upgrading safe?" A version number plus a changelog is the contract that answers it.

### Semantic versioning

For anything with consumers, `MAJOR.MINOR.PATCH`, with meaning in the number:

```
  MAJOR  breaking change — consumers must change their code to upgrade
  MINOR  new functionality, backward-compatible — safe to upgrade
  PATCH  bug fix, backward-compatible — safe to upgrade
```

The number is a promise, so the code must match it. A "patch" that changes behavior consumers relied on is a major in disguise (Hyrum's Law — see `api-and-interface-design`). Unsure whether a change breaks? Assume it does; a surprise major is far cheaper than a broken consumer.

### Tag the release; the tag is the source of truth

A release is an immutable point in history, not a moving branch. Tag it so it can always be reproduced:

```bash
git tag -a v1.4.0 -m "Release 1.4.0"
git push origin v1.4.0
```

Derive the version from the tag instead of hand-editing it in scattered files, so artifact, tag, and changelog can never disagree.

### A changelog written for humans

Not `git log` — the curated, consumer-facing answer to "what changed and do I care?", grouped by `Added / Changed / Fixed / Deprecated / Removed / Security`, newest on top, phrased around user impact rather than internal mechanics:

```markdown
## [1.4.0] - 2025-06-12
### Added
- Bulk task import via CSV
### Fixed
- Timezone drift in recurring task due dates
### Deprecated
- `GET /v1/tasks/all` — use the paginated `GET /v1/tasks` (removal in 2.0)
```

Write the entry in the same change that makes the change, while impact is fresh — not reconstructed from commit archaeology at release time. Breaking changes get a migration note and a deprecation window (the `deprecation-and-migration` skill); shipping the release itself belongs to `shipping-and-launch`. This section is the versioning contract feeding it.

## Excuses that don't hold

| Rationalization | Reality |
|---|---|
| "I'll commit when the feature is done" | One giant commit can't be reviewed, debugged, or reverted. Commit each slice. |
| "The message doesn't matter" | Messages are documentation; future you and future agents need the what and why. |
| "I'll squash it all later" | Squashing destroys the development narrative. Clean incremental commits from the start. |
| "Branches add overhead" | Short-lived branches are free and prevent collisions. Long-lived ones are the problem — merge in 1–3 days. |
| "I'll split this change later" | Large changes review harder, deploy riskier, revert worse. Split before submitting. |
| "I don't need a .gitignore" | Until `.env` with production secrets gets committed. Set it up immediately. |
| "It's just a small fix, bump the patch" | Check what consumers can observe; a relied-upon behavior change is a major at any diff size. |
| "The changelog is just the commit log" | Commits serve you; the changelog serves consumers, curated by impact. Raw commits bury what matters. |
| "We'll write the changelog at release time" | By then impact is reconstructed from memory and half is missing. Write it with the change. |

## Red flags

- Large uncommitted changes accumulating
- Messages like "fix", "update", "misc"
- Formatting mixed with behavior changes
- No `.gitignore` in the project
- `node_modules/`, `.env`, or build artifacts being committed
- Long-lived branches diverging significantly from main
- Force-pushing to shared branches
- A breaking change shipped as a minor or patch bump
- A release with no tag, or a version hand-edited out of sync with the tag
- A user-facing release with no changelog entry, or a changelog of dumped commit messages

## Verification

Every commit:

- [ ] Does one logical thing
- [ ] Message explains the why and follows type conventions
- [ ] Tests pass before committing
- [ ] No secrets in the diff
- [ ] No formatting-only changes mixed with behavior changes
- [ ] `.gitignore` covers the standard exclusions

Every release (anything with consumers):

- [ ] Bump matches the change: breaking → major, additive → minor, fix → patch
- [ ] Release tagged; version derived from the tag, not hand-edited out of sync
- [ ] Changelog carries a curated, human-readable entry grouped by impact
