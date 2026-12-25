---
name: retro
description: "Run a retrospective over a coding session."
disable-model-invocation: true
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

The user wants a **retrospective**. Your subject is not the code that was written but the coding agent's **environment** — the steering files, checks, and tooling around it — and how changing that environment would make future runs go better.

## Steps

1. Load the `writing-for-agents` skill first; it is the style guide for steering files and everything you propose should follow it.

2. Read the primary sources for the session the user names, which may mean digging through session logs on this machine. With no session named, work on the current one.

3. Hunt for improvements under these headings:

- **Navigation** — could the agent find the right files quickly, or are dependencies between files hidden? Would a **navigation pointer** have shortened the search? _Reach for this when_ the session spent a long time locating one piece of information.
- **Automated checks** — could a check have caught the errors the agent made: linting, typing, tests, filesystem linters? Read the repo's own check command before proposing anything (the `lint`/`check` scripts in `package.json` or the build tool, the CI workflow), because a check that exists but is unwired or silently broken is the finding, not a reason to reinvent it. A repo with no **guardrail** at all — no pre-commit hook and no CI job running its lint/typecheck/test command — is itself a finding; an un-linted repo is a standing missed opportunity, not a neutral default. _Reach for this when_ the agent made a mistake a check could have caught, or when the repo has no guardrail.
- **Coding standards** — should the **reviewer agent** enforce a new rule, or should an existing one be dropped or clarified? Classify the violation before answering. A **mechanical** one — a fixed syntactic pattern, a banned API, an import shape, a file-location rule — gets a deterministic check, full stop: a custom rule in the repo's own linter, a new pre-commit hook, or a new CI job, whichever the language and existing guardrail make cheapest. Building the check beats writing the rule. Keep `CODING_STANDARDS.md` for genuine **judgement calls**: cross-file consistency, "matches the surrounding style", anything no guardrail could substitute for. _Reach for this when_ the reviewer agent let a mistake through.
- **Global AGENTS.md** — are there steering instructions that belong in coding standards, or in automated checks, instead? _Reach for this when_ AGENTS.md has grown large, whether in the repo or in the user's global scope.
- **Tool economy** — did expensive tool calls happen that could be streamlined? Is any custom tooling (a CLI, an MCP server) particularly wasteful with tokens? _Reach for this when_ a tool call cost more than it should have.
- **No-ops** — instructions in steering files that change nothing about the agent's behaviour. _Reach for this when_ the steering files are large and unwieldy.
- **Information access** — where could the agent simply be given more to work with: teeing dev server logs, read-only access to third-party services? _Reach for this when_ a crucial piece of information was out of reach.

4. Present the candidates to the user, most severe first.

## Background worth keeping in mind

### Implementation carries the context pressure; review does not

All work passes through two stages. The implementation agent explores, writes code, and debugs failures, so it carries the most **context pressure**. The review agent receives a diff and needs no exploration, often writing no code and debugging nothing, so it carries the least. That asymmetry is why coding standards belong to the reviewer agent rather than the implementation agent.

### The files in play

- `CLAUDE.md` / `AGENTS.md` — pushed into the context window of every agent working in the repo, so use them incredibly sparingly, mostly for **navigation pointers** to other files.
- `CODING_STANDARDS.md` — read during review rather than implementation. Once it passes roughly 1,000 lines, add **navigation pointers** to docs folders.
- Docs — reference material that other files point at. Look for existing docs before writing new ones.
- Skills — good for docs, since their descriptions enter the agent's context window, and for user-invoked commands. Follow the `writing-for-agents` skill when shaping them.
