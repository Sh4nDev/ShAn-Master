---
name: using-git-worktrees
description: Set up an isolated workspace before feature work or plan execution — detect existing isolation first, prefer native worktree tooling, and fall back to git worktree only when nothing native exists.
---

# Isolated workspaces with git worktrees

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Feature work should happen away from the user's current checkout. The order of preference is fixed: notice isolation that already exists, use the platform's own worktree tooling if there is any, and only then drive `git worktree` by hand. Fighting the harness helps nobody.

Open by announcing: "I'm using the using-git-worktrees skill to set up an isolated workspace."

## Step 0 — Are you already isolated?

Check before creating anything:

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
BRANCH=$(git branch --show-current)
START_HEAD=$(git rev-parse --verify HEAD 2>/dev/null || echo unborn)
printf 'GIT_DIR=%s\nGIT_COMMON=%s\nBRANCH=%s\nSTART_HEAD=%s\n' "$GIT_DIR" "$GIT_COMMON" "$BRANCH" "$START_HEAD"
```

Note the printed `START_HEAD`; Step 1a may need it if a native tool creates the worktree.

Guard against submodules, which mimic worktrees:

```bash
# A path here means submodule, not worktree — treat as a normal repo
git rev-parse --show-superproject-working-tree 2>/dev/null
```

**`GIT_DIR != GIT_COMMON` and not a submodule:** you are already in a linked worktree. Create nothing; go straight to Step 2. Report the branch state: "Already in isolated workspace at `<path>` on branch `<name>`." — or, for a detached HEAD, "Already in isolated workspace at `<path>` (detached HEAD, externally managed). Branch creation needed at finish time."

**`GIT_DIR == GIT_COMMON`, or inside a submodule:** ordinary checkout. If the user has not already stated a worktree preference in their instructions, ask first: "Would you like me to set up an isolated worktree? It protects your current branch from changes." A declared preference needs no asking. If they decline, work in place and continue at Step 2.

## Step 1 — Create the workspace

### 1a. Native tooling first

With consent in hand, look for a built-in mechanism: an `EnterWorktree`/`create_worktree`-style tool, a `/worktree` command, a `--worktree` flag. If one exists, use it — passing `<START_HEAD>` if it accepts a base ref — because it owns placement, branch creation and cleanup. Running `git worktree add` alongside it creates state the harness cannot see or manage.

Mind where the session ends up: some tools move you into the new worktree, others return a path and leave you in the old checkout. Either way, the base check below, Steps 2–3 and all the actual work happen in the new worktree path.

**Verify the base commit** (skip when `<START_HEAD>` is `unborn`). Native tools sometimes start from the remote default branch, stranding unpushed local commits such as a freshly written plan. In the new worktree:

```bash
if [ "$(git rev-parse HEAD)" != "<START_HEAD>" ]; then
    if git merge-base --is-ancestor HEAD "<START_HEAD>"; then
        git merge --ff-only "<START_HEAD>"
    elif ! git merge-base --is-ancestor "<START_HEAD>" HEAD; then
        echo "DIVERGED: worktree=$(git rev-parse --short HEAD) start=<START_HEAD>"
    fi
fi
```

A `DIVERGED:` line, or a failed fast-forward, means stop and ask which commit to build on before resetting anything. Otherwise proceed to Step 2. Step 1b is only for when no native tool exists at all.

### 1b. Manual git fallback

**Choosing the directory**, in priority order — an explicit user preference always beats what the filesystem suggests:

1. A worktree directory declared in your instructions: use it, no questions.
2. An existing project-local directory: `.worktrees/` (preferred) or `worktrees/`; if both exist, `.worktrees/` wins.

   ```bash
   ls -d .worktrees 2>/dev/null
   ls -d worktrees 2>/dev/null
   ```

3. No guidance at all: default to `.worktrees/` at the project root.

**Ignore check (project-local directories only).** Skip it for paths outside the repo, where `git check-ignore` exits 128. Inside the repo, the directory must be ignored before you create anything in it, or the whole worktree can be committed by accident:

```bash
git check-ignore -q "<project-local-worktree-dir>/"
```

Exit 1 means not ignored: add it to `.gitignore`, commit that change, then continue.

**Create it:**

```bash
worktree_path="$LOCATION/$BRANCH_NAME"
git worktree add "$worktree_path" -b "$BRANCH_NAME"
cd "$worktree_path"
```

If creation fails on permissions (a sandbox denial), tell the user the sandbox blocked it and that you are working in the current directory instead; run setup and baseline tests in place.

## Step 2 — Project setup

Detect the stack and install accordingly:

```bash
if [ -f package.json ]; then npm install; fi                                     # Node.js
if [ -f Cargo.toml ]; then cargo build; fi                                         # Rust
if [ -f requirements.txt ]; then pip install -r requirements.txt; fi              # Python
if [ -f poetry.lock ] || grep -q '\[tool\.poetry\]' pyproject.toml 2>/dev/null; then poetry install; fi
if [ -f go.mod ]; then go mod download; fi                                         # Go
```

## Step 3 — Clean baseline

Run the project's tests (`npm test`, `cargo test`, `pytest`, `go test ./...`, as appropriate) so later failures are attributable to your changes. Failures: report them and ask whether to proceed or investigate. Passing: report ready:

```
Worktree ready at <full-path>
Tests passing (<N> tests, 0 failures)
Ready to implement <feature-name>
```

## Quick reference

| Situation | Move |
|---|---|
| Already in a linked worktree | Skip creation (Step 0) |
| Inside a submodule | Treat as normal repo (Step 0 guard) |
| Native worktree tool exists | Use it (Step 1a) |
| No native tool | Manual git fallback (Step 1b) |
| `.worktrees/` or `worktrees/` exists | Use it, after the ignore check |
| Both exist | `.worktrees/` |
| Neither exists | Instructions first, else `.worktrees/` |
| Directory not ignored | `.gitignore` entry plus commit |
| Permission error creating | Sandbox fallback: work in place |
| Baseline tests fail | Report, then ask |
| No `package.json`/`Cargo.toml` | Skip dependency install |
| Plan spans several repos | Matching worktree in each, same branch name |

## Excuses that do not hold

- "Obviously I'm not in a worktree." Harness-made isolation and submodules both fool eyeballing; Step 0's commands settle it.
- "`git worktree add` is faster than finding the native tool." Bypassing the native tool is the classic mistake — it leaves phantom state the harness cannot manage.
- "The directory is surely ignored." Run `git check-ignore`; an unignored worktree directory commits the entire tree.
- "Any directory name works." Declared preference beats existing directory beats the `.worktrees/` default.
- "Baseline tests can wait." A dirty baseline makes every later failure ambiguous, and proceeding past failures is the user's call.
