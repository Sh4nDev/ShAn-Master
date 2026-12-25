---
name: audit-context-building
description: Getting to know a codebase before hunting bugs in it — what each function assumes, what it guarantees, and what it leans on elsewhere. Use at the start of an audit, threat model or architecture review over unfamiliar code, ahead of any vulnerability-hunting pass.
allowed-tools: Workflow Task Read Grep Glob
---

# Building audit context first

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

The output here is understanding, not verdicts. This phase runs before
anyone goes looking for bugs, and its job is to feed that later work.

## When this is the right phase

At the opening of an audit, a threat model or an architecture review,
while the code is still unfamiliar. It also earns its place when an
earlier pass produced findings nobody could judge, because nobody had
mapped how the system fits together.

## What stays out of this phase

No naming vulnerabilities, proposing fixes, writing proofs-of-concept
or rating severity. All of that belongs to the hunting phase, which
runs next with the full picture available. When code relies on
something that nothing checks, write that down plainly and move on —
whether it matters gets decided later.

On code you already understand, this is not worth the tokens.

## Keep the analysis out of this context

The analysis is long, and this context has to survive in order to use
it, so dispatch the work instead of doing it inline:

- **A whole codebase, or more than one function** — run
  `/audit-context-building:audit-context <path>`. It orients itself,
  analyses each function in its own subagent, and writes
  `audit-context/DOSSIER.md` plus one file per function under
  `audit-context/functions/`. Only compact records come back here.
- **One function** — send the
  `audit-context-building:function-analyzer` agent at it. Its prose
  goes to disk; a record comes back.

Then work from what returns: the index, the assumptions nothing
enforces, the open questions. Open a function's file when you need its
detail.

Enforcement comes from the workflow, not from this text: a subagent
bound to a return schema cannot return prose. Treat this section as
routing, and actually route.

## Reading what comes back

Each record states what must always hold (with the line showing it),
what the function takes on faith (with whatever establishes it), which
functions it calls and what it needs from each, and anything still
unclear. The dossier adds the rules spanning several functions, who can
reach what, and where the complicated parts cluster.

Two things outweigh the rest:

- **Assumptions marked `nothing found`.** The code counts on something
  being true and nothing anywhere makes it true. This is the most
  valuable thing you can hand the hunting phase.
- **The open questions.** An honest list of what remains unclear beats
  a confident answer that turns out wrong. Carry them forward rather
  than closing them out.

When two records disagree, quote both instead of quietly reconciling
them. That disagreement is a fact about the code, not a flaw in the
analysis.

## The format

[ANALYSIS_FORMAT.md](resources/ANALYSIS_FORMAT.md) defines it, and
[FUNCTION_MICRO_ANALYSIS_EXAMPLE.md](resources/FUNCTION_MICRO_ANALYSIS_EXAMPLE.md)
works examples in C and Solidity. Read them when extending this plugin
or deciding whether a record deserves trust.

The format stays the same whatever the target; what changes is what
fills each slot and what counts as a call you cannot see inside.
[DOMAIN_NOTES.md](resources/DOMAIN_NOTES.md) maps that across smart
contracts, C and C++, decompiled firmware and web services — read it
when the target is not plain source code.

**The rule that matters most: follow the calls.** Whether a function is
correct usually hinges on something another function does, which the
caller alone cannot show you. A limit looks enforced because the value
came back from a function whose name implies it was checked. So read
the callee, walk every path through it rather than only the successful
one, and state what makes each assumption true. When nothing does, use
exactly those words: `nothing found`. Every claim cites a line, or it
becomes an open question.
