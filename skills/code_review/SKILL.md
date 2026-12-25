---
name: code-review
description: "Reviewing everything that changed since a fixed point (commit, branch, tag or merge-base) along two separate axes: Standards — does the code follow this repo's documented coding standards? — and Spec — does it match what the originating issue or spec asked for? Both reviews run in parallel sub-agents and are reported side by side. Use when someone wants a branch, a PR or work-in-progress reviewed, or asks to \"review since X\"."
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Take the changes since a fixed point the user names, and review them
along two axes:

- **Standards**: does the code conform to the coding standards this
  repo documents?
- **Spec**: does it faithfully implement the issue or spec it came
  from?

Each axis runs in its own **parallel sub-agent**, so neither pollutes
the other's context, and this skill brings the two reports together.
Every sub-agent starts with a fresh context window.

The issue tracker should already have been provided. If it has not,
tell the user to run `/setup-matt-pocock-skills`.

## Steps

### 1. Pin down the fixed point

Whatever the user named — a commit SHA, branch, tag, `main`, `HEAD~5` —
is the fixed point. If they named nothing, ask.

The diff is `git diff --merge-base <fixed-point>` together with the
untracked files (`git ls-files --others --exclude-standard`). Commits
come from `git log <fixed-point>..HEAD --oneline`.

Before going further, confirm the fixed point resolves
(`git rev-parse <fixed-point>`) and the diff is not empty. A bad ref or
an empty diff should fail here, not inside two parallel sub-agents.

### 2. Find the spec

Look for the originating spec in this order:

1. Issue references in commit messages (`#123`, `Closes #45`, GitLab
   `!67`, and the like), fetched through the workflow in the tracker
   doc.
2. A path the user passed as an argument.
3. A spec file under `docs/`, `specs/` or `.scratch/` matching the
   branch name or feature.
4. Nothing found: ask the user where the spec lives. If there is none,
   the **Spec** sub-agent skips its run and reports "no spec
   available".

### 3. Find the standards

Search the repo for every file documenting how code should be written.
`CODING_STANDARDS.md` or `CONTRIBUTING.md`, when present, must be on
the list.

Whatever the repo documents, the Standards axis also carries the
**smell baseline** below — a fixed set of Fowler code smells
(_Refactoring_, ch.3) that applies even when a repo documents nothing.
Two rules bind it:

- **The repo wins.** A documented standard always overrides the
  baseline; where the repo endorses something the baseline would flag,
  suppress the smell.
- **Always a judgement call.** Each smell is a labelled heuristic
  ("possible Feature Envy"), never a hard violation. As with any
  standard here, skip whatever tooling already enforces.

Each smell reads *what it is* → *how to fix*; match them against the
diff:

- **Mysterious Name**: a function, variable or type whose name hides
  what it does or holds. → rename it; if no honest name comes, the
  design itself is murky.
- **Duplicated Code**: one logic shape appearing in several hunks or
  files in the change. → extract the shared shape and call it from
  both.
- **Feature Envy**: a method reaching into another object's data more
  than its own. → move the method onto the data it envies.
- **Data Clumps**: the same few fields or parameters travelling
  together everywhere — a type wanting to be born. → bundle them into
  one type and pass that.
- **Primitive Obsession**: a primitive or string standing in for a
  domain concept that deserves its own type. → give the concept a small
  type of its own.
- **Repeated Switches**: the same `switch`/`if`-cascade over the same
  type recurring across the change. → polymorphism, or one map both
  sites share.
- **Shotgun Surgery**: one logical change forcing scattered edits
  across many files. → gather what changes together into one module.
- **Divergent Change**: one file or module edited for several unrelated
  reasons. → split it so each module changes for one reason.
- **Speculative Generality**: abstraction, parameters or hooks added
  for needs the spec never states. → delete it, inline back, wait for a
  real need.
- **Message Chains**: long `a.b().c().d()` navigation the caller should
  not depend on. → hide the walk behind one method on the first object.
- **Middle Man**: a class or function that mostly delegates onward. →
  cut it and call the real target directly.
- **Refused Bequest**: a subclass or implementer ignoring or overriding
  most of what it inherits. → drop the inheritance, use composition.

### 4. Launch both sub-agents together

Issue the two calls in parallel, in the foreground, then aggregate
what they return.

The **Standards sub-agent prompt** carries:

- Both diff commands and the commit list.
- The standards-source files from step 3, **plus the smell baseline
  pasted in full** — the sub-agent has no other way to see it.
- The brief: "Report, per file/hunk where relevant, (a) every place the
  diff breaks a documented standard, citing the standard (file + rule);
  and (b) any baseline smell you spot, named, with the hunk quoted.
  Keep hard violations apart from judgement calls: documented-standard
  breaches can be hard, baseline smells are always judgement calls, and
  a documented repo standard overrides the baseline. Skip anything
  tooling enforces."

The **Spec sub-agent prompt** carries:

- Both diff commands and the commit list.
- The spec's path, or its fetched contents.
- The brief: "Report: (a) requirements the spec asked for that are
  missing or partial; (b) behaviour in the diff nobody asked for (scope
  creep); (c) requirements that look implemented but where the
  implementation looks wrong. Quote the spec line behind each
  finding."

No spec means no Spec sub-agent; say so in the final report.

### 5. Bring the reports together

Present both under `## Standards` and `## Spec` headings, verbatim or
lightly tidied. Do **not** merge or rerank the findings — the axes are
separate on purpose (see below).

Close with one line: finding counts per axis, and the worst issue
_within each axis_, if any. Never crown a single winner across axes;
that reranking is exactly what the separation prevents.

## Why keep two axes

A change can pass one and fail the other:

- Standards followed perfectly, wrong thing built → **Standards pass,
  Spec fail.**
- Exactly what the issue asked, project conventions broken → **Spec
  pass, Standards fail.**

Reported separately, neither axis can mask the other.
