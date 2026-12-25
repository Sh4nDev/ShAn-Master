---
name: setup-matt-pocock-skills
description: "Configure this repo for the engineering skills — its issue tracker, triage label vocabulary, and domain doc layout. Run once, before first use of the other engineering skills."
disable-model-invocation: true
---

# Setup Matt Pocock's Skills

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

This scaffolds the per-repo configuration the engineering skills assume:

- **Issue tracker**: where issues live (GitHub by default; local markdown also supported out of the box).
- **Triage labels**: the strings used for the five canonical triage roles.
- **Domain docs**: where `GLOSSARY.md` and ADRs live, and the consumer rules for reading them.

It is prompt-driven rather than a deterministic script: explore, present what you found, confirm with the user, then write.

## Process

### 1. Explore

Understand the repo's starting state from what exists; assume nothing:

- `git remote -v` and `.git/config`: is this a GitHub repo, and which one?
- `AGENTS.md` and `CLAUDE.md` at the repo root: does either exist, and does either already carry an `## Agent skills` section?
- `GLOSSARY.md` and `GLOSSARY-MAP.md` at the root, plus the legacy `CONTEXT.md` / `CONTEXT-MAP.md`. A legacy file that is a glossary of domain terms (not, say, the agent context file `CLAUDE.md` links to) earns an offer to `git mv` it to its `GLOSSARY` name and rewrite those names in `docs/agents/domain.md`.
- `docs/adr/` and any `src/*/docs/adr/` directories.
- `docs/agents/`: does this skill's prior output already exist?
- `.scratch/`: a sign a local-markdown issue tracker convention is already in use.
- Whether the `triage` skill is installed — a `triage` folder alongside this one, or `triage` among your available skills. This decides whether Section B runs at all.
- [Bounded contexts](https://martinfowler.com/bliki/BoundedContext.html) in the DDD sense; almost every repo has just one.

### 2. Present findings and ask

Summarise what is present and what is missing, then take the sections in order: one section, one answer, then the next.

Each section leads with the recommended answer, so the user can accept it in a word. A one-line explainer appears only where the choice genuinely branches, and a section exploration already settled is skipped entirely (Section B when `triage` isn't installed, Section C with only one bounded context).

**Section A: Issue tracker.**

> Explainer: The "issue tracker" is where issues live for this repo. Skills like `to-tickets`, `triage`, and `to-spec` read from and write to it. They need to know whether to call `gh issue create`, write a markdown file under `.scratch/`, or follow some other workflow you describe. Pick the place you actually track work for this repo.

Default posture: these skills were designed for GitHub. A `git remote` pointing at GitHub means proposing GitHub; one pointing at GitLab (`gitlab.com` or a self-hosted host) means proposing GitLab. Otherwise — or if the user prefers — offer:

- **GitHub**: issues in the repo's GitHub Issues, via the `gh` CLI.
- **GitLab**: issues in the repo's GitLab Issues, via the [`glab`](https://gitlab.com/gitlab-org/cli) CLI.
- **Local markdown**: issues as files under `.scratch/<feature>/` in this repo (good for solo projects or repos without a remote).
- **Other** (Jira, Linear, etc.): the user describes the workflow in one paragraph, recorded as freeform prose.

The choice is recorded in `docs/agents/issue-tracker.md`. The GitHub and GitLab templates carry a "PRs as a request surface" flag, defaulted **off**; leave it off — a user who wants external PRs in the triage queue can flip it in the file later.

A GitHub or GitLab tracker needs a reachable repo. If the user picks one and no `git remote` points at that host, get the repo URL from them and wire it up (`git init` if needed, `git remote add origin <url>`) before going further. Done means `gh repo view` / `glab repo view` prints the project from inside this directory; if it can't, stop and tell the user what is missing.

**Section B: Triage label vocabulary.** Skipped entirely when the `triage` skill isn't installed — an uninstalled skill needs no labels.

When it is installed, exactly one question:

> Do you want to keep the default triage labels? (recommended: **yes**)

The defaults are the five canonical roles, each label string equal to its name: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. A **yes** writes them as-is. Only a no — usually because the tracker already uses other names, such as `bug:triage` for `needs-triage` — means collecting overrides, so `triage` applies existing labels instead of creating duplicates.

**Section C: Domain docs.** Default to **single-context**: one `GLOSSARY.md` plus `docs/adr/` at the repo root. That fits almost every repo, so write it without asking.

**Multi-context** — a root `GLOSSARY-MAP.md` pointing to per-context `GLOSSARY.md` files — is offered only when exploration found several bounded contexts; then confirm which layout they want.

### 3. Confirm and edit

Show the user a draft of:

- the `## Agent skills` block for whichever of `CLAUDE.md` / `AGENTS.md` is being edited (selection rules in step 4);
- the contents of `docs/agents/issue-tracker.md`, `docs/agents/domain.md`, and `docs/agents/triage-labels.md` (the last only when `triage` is installed).

They edit before anything is written.

### 4. Write

**Picking the file to edit:**

- `CLAUDE.md` exists → edit it.
- Else `AGENTS.md` exists → edit it.
- Neither exists → ask the user which to create; don't pick for them.

`AGENTS.md` is never created when `CLAUDE.md` already exists, or vice versa; the one already there is always the one edited.

An existing `## Agent skills` block is updated in place rather than duplicated, and user edits to surrounding sections are left alone.

The block:

```markdown
## Agent skills

### Issue tracker

[one-line summary of where issues are tracked]. See `docs/agents/issue-tracker.md`.

### Triage labels

[one-line summary of the label vocabulary]. See `docs/agents/triage-labels.md`.

### Domain docs

[one-line summary of layout: "single-context" or "multi-context"]. See `docs/agents/domain.md`.
```

On GitLab, the `### Issue tracker` summary ends with: "Write merge request (MR) descriptions with the `pr` skill."

The `### Triage labels` sub-block, and `docs/agents/triage-labels.md`, exist only when `triage` is installed and Section B ran; otherwise both are omitted.

Where Section B ran on GitHub or GitLab, create each configured label the tracker lacks (`gh label create` / `glab label create`).

The docs files are then written from the seed templates in this skill folder:

- [issue-tracker-github.md](./issue-tracker-github.md): GitHub issue tracker
- [issue-tracker-gitlab.md](./issue-tracker-gitlab.md): GitLab issue tracker
- [issue-tracker-local.md](./issue-tracker-local.md): local-markdown issue tracker
- [triage-labels.md](./triage-labels.md): label mapping (only if `triage` is installed)
- [domain.md](./domain.md): domain doc consumer rules + layout

For "other" issue trackers, `docs/agents/issue-tracker.md` is written from scratch from the user's description.

### 5. Done

Tell the user setup is complete, and that `docs/agents/*.md` can be edited directly later; re-running this skill is needed only to switch issue trackers or restart from scratch.
