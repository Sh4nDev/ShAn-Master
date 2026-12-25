---
name: writing-for-agents
description: Writing documents that agents consume. Use when creating or editing skills, or modifying AGENTS.md or CLAUDE.md.
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

A reference for any document an agent reads: a skill, an `AGENTS.md` or `CLAUDE.md`, a doc reached through a pointer. Packaging differs between them; the writing does not. The same levers make each predictable, because predictability means the agent follows the same process on every run, not that it produces identical output.

When the document is a skill, also read [`SKILL-MECHANICS.md`](SKILL-MECHANICS.md) for frontmatter, invocation choice, and router skills.

## Context pointers

A **context pointer** is a reference sitting in the agent's context that names material outside the context and encodes when to go and get it. A skill description is one; a line in `AGENTS.md` naming a doc is the same object. What decides whether — and how reliably — the agent reaches the material is the pointer's wording, not its target. Essential material behind a weakly worded pointer is a variance bug: sharpen the wording first, and inline the material only if sharpening fails.

A pointer does two jobs: say what the material is, and list the **branches** that should trigger reaching it — a branch being a distinct case the document handles, so different runs travel different paths through it. Every word of an always-loaded pointer is paid on every turn, so pointers earn even harder pruning than bodies:

- **Front-load the leading word** — the pointer is where it does its triggering work.
- **One trigger per branch.** Synonyms renaming a single branch are that branch written twice; collapse them, keep only genuinely distinct branches.
- **Cut identity the body already carries.**

## The two loads

Every document and pointer spends from one of two budgets.

**Context load** is what always-loaded material costs the agent's window: an `AGENTS.md` line, a skill description, anything present every turn, spending tokens and attention whether it fires or not.

**Cognitive load** is what it costs the human: knowing which documents exist and when to reach for each. The human is the index. This is not a cost to minimise — it is the price of human agency. Spend it where human judgement matters; remove it where it does not.

Material reached only through a pointer escapes context load for the price of the pointer's own line. Material with no pointer at all rides entirely on cognitive load.

## The information hierarchy

Documents are built from two content types: **steps**, the ordered actions the agent performs, and **reference** — definitions, rules, and facts consulted on demand. They mix freely: all steps (a recipe), all reference (a review's rules, this skill), or both. The core decision is where each piece sits on the **information hierarchy**, a ladder ranked by how immediately the agent needs it:

1. **In-file step** — the primary tier: what the agent does, in order.
2. **In-file reference** — consulted on demand. A legitimately flat peer-set, like every rule of a review on one rung, is a fine arrangement rather than a smell.
3. **Disclosed reference** — pushed into a separate file behind a context pointer, loaded only when the pointer fires. This spans a sibling file in the same folder through to fully external reference living anywhere, pointable from any document.

Push too little down and the top bloats; push too much and needed material hides. That tension is the whole decision.

**Progressive disclosure** is the move down the ladder — out of the main file, behind a pointer — so the top stays legible. It is not mainly a token optimisation; it protects the hierarchy. Branching is the cleanest test: inline what every branch needs, disclose what only some branches reach. In a document with steps, reference that should have been disclosed buries those steps and turns attending to them into a coin flip — a variance lever, not just a legibility one.

**Co-location** is the within-file companion. The ladder decides how far down a piece sits; co-location decides what sits beside it once there. A concept's definition, rules, and caveats belong under one heading, not scattered, so reading one part brings its neighbours along. The test: the document should read like documentation written for the agent. Grouped material does; scattered material does not. Scattering is distinct from duplication — duplication repeats one meaning in two places, scattering fragments one meaning across many.

**Sprawl** is the failure mode: a document simply too long, even with every line live and unique. Attention thins across the excess, and each extra line is another to keep relevant. The cure is the ladder — disclose reference behind pointers, and split by branch or sequence so each path carries only what it needs.

## Steps and completion criteria

Every step ends on a **completion criterion**: the condition telling the agent the work is done. Two properties make it a lever.

**Clarity** — can the agent tell done from not-done? A vague bound ("understanding reached") invites **premature completion**, ending the step before it is genuinely done as attention slips toward being done. The visible steps still ahead, the **post-completion steps**, supply the pull; the criterion's clarity is the resistance. Defend in order: sharpen the bound first, since that is local and cheap. Only if the bound is irreducibly fuzzy and the rush is actually observed, hide the later steps by splitting the sequence — and hiding works only across a real context boundary, a hand-off or subagent dispatch. An inline call leaves later steps in context and clears nothing.

**Demand** — how much the criterion requires. "Every modified model accounted for" forces thorough work where "produce a change list" does not. Demand drives **legwork**, the digging done inside the work, latent in the wording rather than written as its own step. It is not step-bound: "every rule applied" binds a body of flat reference just as "every step done" binds a sequence, which is how an all-reference document still carries an exhaustiveness bar.

The strongest criteria are both checkable and exhaustive.

## When to split

Splitting one document into two spends one of the two loads, so split only when the cut earns it. **By sequence:** split a run of steps where the post-completion steps tempt the agent to rush the one in front of it; keeping them out of view drives more legwork on the current task. Beware the reverse — merging sequences exposes each step's later steps to what follows, inviting premature completion. **By invocation** is skill-specific; see [`SKILL-MECHANICS.md`](SKILL-MECHANICS.md).

## Leading words

A **leading word** is a compact concept already living in the model's pretraining that the agent thinks with while running the document — *lesson*, *fog of war*, *tracer bullets*. Repeated as a token, never as a sentence, it accumulates a distributed definition and anchors a whole region of behaviour in the fewest tokens, recruiting priors the model already holds. Coining your own works if defined clearly, but a made-up word recruits no priors: you pay in definition tokens what a pretrained word gives free. Reach for an existing word first.

It anchors twice. In the body, **execution**: the agent reaches for the same behaviour each time the word appears, and inside flat reference it focuses attention on a class of thing to look for. In a pointer, **invocation**: when the same word lives in prompts, docs, and codebase, the agent links that shared language to the material and reaches it more reliably.

Hunt for refactor opportunities. A triad spelled out at three sites, a pointer spending a sentence gesturing at one idea — each is a passage begging to collapse into a single token:

- "fast, deterministic, low-overhead" → *tight* (a *tight* loop).
- "a loop you believe in" → *red*, turning a fuzzy gate into a binary observable state: the loop goes *red* on the bug, or it does not.

You win twice: fewer tokens, and a sharper hook for the agent's thinking. Assume every document carries restatements that leading words retire. Go find them.

**Negation** is the failure mode beside this lever. Steering by prohibition drags the forbidden behaviour into context and makes it more available, not less: "don't think of an elephant" leaves only the elephant, because negation is a weak modifier that the strongly activated concept overruns, so the ban half-reads as an instruction to do the thing. Prompt the **positive** — state the target behaviour ("write one-line comments") so the banned one is never spoken. A prohibition earns its place only as a hard guardrail that cannot be phrased positively, and even then it pairs with the positive target so attention lands on what to do.

## Pruning

- **Single source of truth:** each meaning lives in one authoritative place, so changing behaviour is a one-place edit. **Duplication** — the same meaning in several places — costs maintenance and tokens and inflates a meaning's prominence on the ladder past its real rank. It is the accidental inverse of a leading word, which repeats a token on purpose, never the meaning.
- **The environment is a source of truth too** — `package.json` scripts, config files, directory layout, `--help` output. A document restating it is a **cache**, a copy of a lookup, earning its load only when the lookup is expensive. Cache what looking cannot find: the unwritten convention, the reason behind a choice, the gotcha no config confesses. Leave one-file, one-command lookups to the environment, where they cannot go stale.
- **Relevance, line by line:** does it still bear on what the document does? Lines lose relevance by never bearing on the task — mere exposition, or a branch that should be disclosed — or by going stale as behaviour and world change. Shorter documents are easier to keep relevant. Without pruning discipline the default fate is **sediment**: stale layers settling because adding feels safe and removing feels risky, until you must core down through them to find what is still live.
- **No-ops, sentence by sentence:** an instruction the model already obeys by default pays load to say nothing. The test — does it change behaviour versus the default? — is model-relative, not reader-relative. Two people disagreeing about a no-op disagree about the default, and settle it by running the document, not by debate. A failing sentence gets deleted whole, not trimmed. The same test grades leading words: one too weak to beat the default (*be thorough* when the agent is already thorough-ish) is a no-op, and the fix is a stronger word (*relentless*), not a different technique.
