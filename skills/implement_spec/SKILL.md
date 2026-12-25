---
name: implement-spec
description: "Turn the output of /to-spec and /to-tickets into finished code."
disable-model-invocation: true
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

You are holding a spec, and alongside it a set of tickets that break the spec into buildable pieces.

An issue tracker should already be configured. If none was provided, tell the user to run `/setup-matt-pocock-skills` first.

The end state you are aiming for: the whole spec landed on one **integration branch**, with every ticket closed through whatever mechanism the tracker uses.

Treat the tickets as a dependency graph, not a checklist. Blocking edges between them mean that at any moment only a **frontier** of unblocked tickets can be picked up.

Hand every piece of hands-on work — debugging included — to subagents, each starting from a clean context.

Keep messages to and from those subagents short. Point them at sources (the spec, the tickets, research notes, earlier commits) rather than pasting content that already lives behind a pointer.

Run **implementer subagents** in the background whenever possible so several tickets move at once.

## How to run it

1. Read the spec and tickets until you understand the shape of the graph.

2. If tickets need groundwork first, optionally send an **exploration subagent** to survey the relevant code or external docs. It needs write access, and its markdown notes should live outside the repo where every later subagent can reach them — that keeps implementers focused on building.

3. Create the integration branch. When the tracker closes work via PRs, or the user asks for a PR, open a draft after the first merge in step 5 (a branch with nothing ahead of main cannot open one), and mark it as closing the spec and its tickets.

4. Give each ticket its own fresh **implementer subagent**, in its own worktree on its own branch. Each implementer:
   - verifies its worktree sits on the integration branch, resetting onto it if not;
   - builds the ticket through the `tdd` skill;
   - merges the integration branch tip into its branch before declaring itself done.

5. As each implementer finishes, have a **merger subagent** bring its branch into the integration branch.

6. Whenever a merge unblocks new tickets, immediately launch implementers for them. The frontier should never sit idle.

7. With all tickets merged, run the `code-review` skill against the integration branch, and fix everything it raises in one fresh implementer subagent.

8. If a draft PR exists, refresh its body (keeping the closing references), post the review reports as comments, and mark it ready. Otherwise close each ticket the tracker's way and report the integration branch.

9. Remove the implementer worktrees.
