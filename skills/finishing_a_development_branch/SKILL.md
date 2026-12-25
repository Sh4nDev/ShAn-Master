---
name: finishing-a-development-branch
description: Use when implementation is complete, all tests pass, and you need to decide how to integrate the work.
---

# Finishing a Development Branch

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

**Core principle:** verify tests → detect environment → present options → execute the choice → clean up.

**Announce at the start:** "I'm using the finishing-a-development-branch skill to complete this work."

## Never-committed files are not yours to delete

A file in a worktree that was never committed — anything `git status --porcelain` lists — exists nowhere else: no branch holds it, git history doesn't have it, and it cannot be recovered. Don't delete it by any route: no `rm`, no `git clean`, no `git stash`, no `git checkout`/`git restore`, no `git worktree remove --force`. "Clean up", "remove the worktree", and "delete the branch" don't cover these files; only your human partner's answer about these specific files does.

Ask and get no answer — the question skipped, a non-interactive session, no reply — and the answer is **keep them**: leave the files and their worktree in place, finish the rest of the work, and end your turn with the file list and the question.

## Step 1: Verify the tests

Run the project's full test suite (`npm test` / `cargo test` / `pytest` / `go test ./...`).

**Tests failing?** Report and stop; the menu comes after a green suite:

```
Tests failing (<N> failures). Must fix before completing:

[Show failures]
```

**Tests passing?** Continue to Step 2.

## Step 2: Detect the environment

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
# Capture now, while still inside the workspace — Step 5 changes directory
# before cleanup (Step 6) needs this value
WORKTREE_PATH=$(git rev-parse --show-toplevel)
```

When `GIT_DIR != GIT_COMMON`, list what exists only in this worktree:

```bash
git status --porcelain -uall
```

Any output means the worktree can't be cleaned up until your partner decides those files' fate (Step 6) — though tests and the chosen integration can still proceed.

Superpowers' own plan workspaces and persisted brainstorm sessions ignore themselves, so `git status` omits them and Step 6's `git worktree remove` would delete them without refusing. Check for surviving directories from the worktree top as well:

```bash
find .superpowers/sdd .superpowers/brainstorm -mindepth 1 -maxdepth 1 -type d 2>/dev/null || true
```

Each directory printed — an unfinished or sibling plan workspace, a persisted `--project-dir` brainstorm session — counts alongside the `git status` listing and blocks cleanup until your partner decides.

This detection determines the menu and the cleanup:

| State | Menu | Cleanup |
|-------|------|---------|
| `GIT_DIR == GIT_COMMON` (normal repo) | Standard 3 options | No worktree to clean up |
| `GIT_DIR != GIT_COMMON`, named branch | Standard 3 options | Provenance-based (Step 6) |
| `GIT_DIR != GIT_COMMON`, detached HEAD | Reduced 2 options (no merge) | Externally managed — leave in place |

## Step 3: Determine the base branch

The base is whatever this work forked from — usually named in the plan, the conversation, or the branch's upstream. Unknown? Ask: "This branch split from <your best guess> — is that correct?" Confirm before merging; merging into the wrong base is expensive to undo.

## Step 4: Present the options

**Normal repo or named-branch worktree — exactly these 3:**

```
Implementation complete. What would you like to do?

1. Merge back to <base-branch> locally
2. Push and create a Pull Request
3. Keep the branch as-is (I'll handle it later)

Which option?
```

**Detached HEAD — exactly these 2:**

```
Implementation complete. You're on a detached HEAD (externally managed workspace).

1. Push as new branch and create a Pull Request
2. Keep as-is (I'll handle it later)

Which option?
```

Present the menu exactly as written, concise, every option from the list. Discarding work happens only when your partner explicitly asks (see below). Wait for their answer — the integration decision is theirs.

## Step 5: Execute the choice

### Option 1: Merge locally

```bash
# Main repo root, for CWD safety
MAIN_ROOT=$(git -C "$(git rev-parse --git-common-dir)/.." rev-parse --show-toplevel)
cd "$MAIN_ROOT"

# Merge first — verify success before removing anything
git checkout <base-branch>
git pull
git merge <feature-branch>

# Verify tests on the merged result
<test command>
```

Merged-result tests failing? Stop, leave worktree and branch in place, and investigate — nothing has been pushed, so the merge is local and recoverable.

Merged result green? Clean up the worktree (Step 6), then delete the branch: `git branch -d <feature-branch>`.

### Option 2: Push and create a PR

```bash
git push -u origin <feature-branch>
# From a detached HEAD, name the new branch on the remote:
# git push origin HEAD:refs/heads/<new-branch>
```

Then create the pull/merge request against <base-branch> with the forge's tooling — its CLI if available, or the creation URL most forges print on push — following the repo's PR template and conventions, and report the URL to your partner.

If a plan executor's final message listed deferred minors or parked findings, copy those lines into the PR description under "Deferred items": that's where your partner reviews, and it outlives the session.

Keep the worktree — PR feedback gets iterated on there.

### Option 3: Keep as-is

Report: "Keeping branch <name>. Worktree preserved at <path>."

### If your partner asks to discard the work

This path exists only as a response to an explicit request to throw the work away. Confirm first:

```
This will permanently delete:
- Branch <name>
- All commits: <commit-list>
- Worktree at <path>

Type 'discard' to confirm.
```

Wait for that exact confirmation. When it arrives, move to the main repo root:

```bash
MAIN_ROOT=$(git -C "$(git rev-parse --git-common-dir)/.." rev-parse --show-toplevel)
cd "$MAIN_ROOT"
```

Then clean up the worktree (Step 6) and force-delete the branch: `git branch -D <feature-branch>`.

## Step 6: Clean up the workspace

**Runs for Option 1 and confirmed discards only** — Options 2 and 3 always preserve the worktree. Both callers have already changed into the main repo root (worktree removal must run from outside the worktree) and use the `GIT_DIR`/`GIT_COMMON`/`WORKTREE_PATH` values captured in Step 2, before that directory change.

**`GIT_DIR == GIT_COMMON`:** normal repo, nothing to clean. Done.

**`WORKTREE_PATH` under `.worktrees/` or `worktrees/`, or under your instructions' declared worktree directory:** superpowers created this worktree, so cleanup is ours. Run the removal only when both Step 2 checks, re-run against `"$WORKTREE_PATH"` — `git -C "$WORKTREE_PATH" status --porcelain -uall` and `find "$WORKTREE_PATH/.superpowers/sdd" "$WORKTREE_PATH/.superpowers/brainstorm" -mindepth 1 -maxdepth 1 -type d 2>/dev/null || true` — print nothing, remembering `git worktree remove` deletes `.superpowers/` without refusing:

```bash
git worktree remove "$WORKTREE_PATH"
git worktree prune  # self-healing: clear stale registrations
```

**Removal refused** (`contains modified or untracked files`), or Step 2 listed files: the worktree holds things existing nowhere else — uncommitted plans, notes, scratch work. Stop cleanup. Leave worktree, files, and branch exactly as they are, and ask:

```
Merged and tested. I stopped before removing the worktree, because these
files in <path> were never committed and exist nowhere else (not in git
history):

<file list>

a. Commit them to <branch>, then I remove the worktree
b. Move them into <main repo root>, then I remove the worktree
c. Delete them permanently
d. Leave the worktree as it is

Which?
```

Act only on the choice they pick. No answer means (d), leave the worktree. Never choose (c) for them, and never describe deleted files as recoverable.

Directories under `.superpowers/` are local scratch and mockups, not branch commits: move them into `<main repo root>`, delete them, or leave the worktree — never commit or force-add (`git add -f`) them. Once both Step 2 checks print nothing, remove the worktree.

**Otherwise:** the host environment owns this workspace — leave it in place, using a platform workspace-exit tool if one is provided.

## Quick reference

| Option | Merge | Push | Keep worktree | Clean up branch |
|--------|-------|------|---------------|-----------------|
| 1. Merge locally | yes | - | - | yes |
| 2. Create PR | - | yes | yes | - |
| 3. Keep as-is | - | - | yes | - |
| Discard (explicit request only) | - | - | - | yes (force) |

## Excuses that don't hold

| Excuse | Reality |
|--------|---------|
| "Tests passed earlier this session" | Run the suite on the tree you're about to integrate; a green run proves only the tree it ran on. |
| "They obviously want it merged" | Integration is your partner's decision. Present the menu and wait. |
| "They seem done — I'll offer to discard it" | The menu is complete as written. Discard happens only when asked for in so many words. |
| "'Yeah, get rid of it' counts as confirmation" | Only the typed word `discard` authorizes deletion. |
| "The PR is up, so the worktree is clutter" | PR feedback gets fixed in that worktree; it stays until the work lands. |
| "This other worktree looks stale — clean it too" | Clean only worktrees under `.worktrees/` or `worktrees/`, or your declared worktree directory. The rest belongs to the host. |
| "Removal refused — `--force` just finishes cleanup" | Refusal means files exist only there. `--force` destroys them permanently. Show your partner and ask. |
| "Delete the untracked files first, then removal works" | Same loss as `--force` — `rm`, `git clean`, and `git stash` are all deletion here. Show the list and ask. |
| "They said clean up, so that covers these files" | They asked to clean a worktree; they haven't seen these files. Ask about the files. |
| "I asked, it was skipped, I'll use my judgment" | A skipped question isn't a yes. Keep the files, leave the worktree, ask in your final message. |
| "They're only scratch notes" | You can't know their worth. Only your partner can. |
| "They can be restored from git history" | Never-committed files aren't in git history. Deleted means gone. |
| "The merged-result failure is probably flaky" | A failing merged result stops everything; branch and worktree stay while you investigate. |
| "The base branch is obviously main" | Confirm the fork point or ask. Wrong-base merges are expensive to undo. |
| "The push was rejected — force-push will fix it" | Rejection means the remote moved. Investigate; force-push only on explicit request. |
