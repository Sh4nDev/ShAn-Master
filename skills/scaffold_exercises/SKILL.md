---
name: scaffold-exercises
description: Create exercise directory structures — sections, problems, solutions, explainers — that pass linting. Use it when someone wants exercises scaffolded, exercise stubs created, or a new course section set up.
---

# Scaffolding Course Exercises

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Build exercise directories that pass `pnpm ai-hero-cli internal lint`, then commit them with `git commit`.

## How directories are named

- **Sections** live inside `exercises/` as `XX-section-name/`, for example `01-retrieval-skill-building`.
- **Exercises** live inside a section as `XX.YY-exercise-name/`, for example `01.03-retrieval-with-bm25`.
- The section number is `XX`; the exercise number is `XX.YY`.
- Names use dash-case: lowercase words joined by hyphens.

## The three exercise variants

Every exercise needs at least one of these subfolders:

- `problem/` — the student's workspace, with TODOs
- `solution/` — the reference implementation
- `explainer/` — conceptual material, no TODOs

Stubbing defaults to `explainer/` unless the plan says otherwise.

## Files each variant must contain

Every subfolder (`problem/`, `solution/`, `explainer/`) needs a `readme.md` that is **not empty** — real content, even a single title line, counts — and contains no broken links. For a stub, a title plus a description is enough:

```md
# Exercise Title

Description here
```

A subfolder that carries code also needs a `main.ts` of more than one line, but a readme-only stub is perfectly acceptable.

## Workflow

1. **Read the plan** and pull out section names, exercise names, and variant types.
2. **Create the directories** with `mkdir -p` for each path.
3. **Write stub readmes** — one `readme.md` per variant folder, carrying its title.
4. **Run the linter**: `pnpm ai-hero-cli internal lint`.
5. **Fix whatever it reports**, iterating until lint passes.

## What the linter checks

`pnpm ai-hero-cli internal lint` verifies that:

- Each exercise has variant subfolders (`problem/`, `solution/`, `explainer/`)
- At least one of `problem/`, `explainer/`, or `explainer.1/` exists
- `readme.md` exists and is non-empty in the primary subfolder
- There are no `.gitkeep` files
- There are no `speaker-notes.md` files
- Readmes contain no broken links
- Readmes contain no `pnpm run exercise` commands
- Each subfolder has a `main.ts`, unless it is readme-only

## Moving or renumbering exercises

1. Rename with `git mv`, never plain `mv`, so history is preserved.
2. Update the numeric prefix to keep the ordering right.
3. Re-run lint after the move.

```bash
git mv exercises/01-retrieval/01.03-embeddings exercises/01-retrieval/01.04-embeddings
```

## Worked example: stubbing from a plan

Given this plan:

```
Section 05: Memory Skill Building
- 05.01 Introduction to Memory
- 05.02 Short-term Memory (explainer + problem + solution)
- 05.03 Long-term Memory
```

Create the directories:

```bash
mkdir -p exercises/05-memory-skill-building/05.01-introduction-to-memory/explainer
mkdir -p exercises/05-memory-skill-building/05.02-short-term-memory/{explainer,problem,solution}
mkdir -p exercises/05-memory-skill-building/05.03-long-term-memory/explainer
```

Then stub each readme with its title:

```
exercises/05-memory-skill-building/05.01-introduction-to-memory/explainer/readme.md -> "# Introduction to Memory"
exercises/05-memory-skill-building/05.02-short-term-memory/explainer/readme.md -> "# Short-term Memory"
exercises/05-memory-skill-building/05.02-short-term-memory/problem/readme.md -> "# Short-term Memory"
exercises/05-memory-skill-building/05.02-short-term-memory/solution/readme.md -> "# Short-term Memory"
exercises/05-memory-skill-building/05.03-long-term-memory/explainer/readme.md -> "# Long-term Memory"
```
