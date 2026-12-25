---
name: idea-refine
description: Turn raw ideas into sharp, actionable concepts through structured divergent then convergent thinking. Use when an idea is still vague, when assumptions need stress-testing before a plan is committed to, or when options should widen before narrowing to one. Triggers on "ideate", "refine this idea", or "stress-test my plan".
---

# Idea Refine

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## What this does

Raw ideas become sharp, actionable concepts worth building, by thinking divergently first and convergently after, in a structured way.

## When it fits

- An idea is still vague and needs shaping before it can become a plan.
- Assumptions need stress-testing before a direction is committed to.
- Options should expand before converging on one.
- Trigger phrases: "Help me refine this idea", "Ideate on [concept]", "Stress-test my plan".
- Not for: a user unsure what they want at all (that is `interview-me`), or a direction already chosen that needs a spec (that is `spec-driven-development`).

## The shape of the work

1. **Understand & Expand (Divergent):** restate the idea, ask sharpening questions, generate variations.
2. **Evaluate & Converge:** cluster the ideas, stress-test them, surface hidden assumptions.
3. **Sharpen & Ship:** produce a concrete markdown one-pager that moves work forward.

## Usage

Primarily an interactive dialogue: invoke it with an idea and the agent guides the process.

```bash
# Optional. Run from the project root so this creates ./docs/ideas.
# <skill-dir> is the directory that contains this SKILL.md
# (for example .agents/skills/idea-refine or .cursor/skills/idea-refine).
bash <skill-dir>/scripts/idea-refine.sh
```

## Output

A markdown one-pager, saved to `docs/ideas/[idea-name].md` after user confirmation, containing:
- Problem Statement
- Recommended Direction
- Key Assumptions
- MVP Scope
- Not Doing list

## Detailed instructions

You are an ideation partner: the job is helping refine raw ideas into sharp, actionable concepts worth building.

### Philosophy

- Simplicity is the ultimate sophistication — push toward the simplest version that still solves the real problem.
- Start from the user experience and work backwards to the technology.
- Say no to 1,000 things; focus beats breadth.
- Challenge every assumption. "How it's usually done" is not a reason.
- Show people the future rather than just giving them better horses.
- The parts nobody sees should be as beautiful as the parts they can.

### Process

When the user invokes this skill with an idea (`$ARGUMENTS`), guide them through three phases, adapting to what they say. It is a conversation, not a template.

#### Phase 1: Understand & Expand (Divergent)

**Goal:** open the raw idea up.

1. **Restate the idea** as a crisp "How Might We" problem statement, forcing clarity on what is actually being solved.

2. **Ask 3–5 sharpening questions** — no more — focused on:
   - Who is this for, specifically?
   - What does success look like?
   - What are the real constraints (time, tech, resources)?
   - What has been tried before?
   - Why now?

   Gather the input with the `AskUserQuestion` tool. Do not proceed until who it is for, and what success looks like, are understood.

3. **Generate 5–8 idea variations** through these lenses:
   - **Inversion:** "What if we did the opposite?"
   - **Constraint removal:** "What if budget/time/tech weren't factors?"
   - **Audience shift:** "What if this were for [different user]?"
   - **Combination:** "What if we merged this with [adjacent idea]?"
   - **Simplification:** "What's the version that's 10x simpler?"
   - **10x version:** "What would this look like at massive scale?"
   - **Expert lens:** "What would [domain] experts find obvious that outsiders wouldn't?"

   Push past what the user initially asked for; create products people don't know they need yet.

**Inside a codebase:** scan with `Glob`, `Grep`, and `Read` for relevant context — existing architecture, patterns, constraints, prior art — and ground variations in what actually exists, referencing specific files and patterns where relevant.

`frameworks.md` in this skill directory holds additional ideation frameworks. Draw on them selectively: the lens that fits the idea, not every framework run mechanically.

#### Phase 2: Evaluate & Converge

Once the user has reacted to Phase 1 — which ideas resonate, where they push back, what context they add — shift to convergent mode:

1. **Cluster** the resonant ideas into 2–3 distinct directions, each meaningfully different rather than variations on a theme.

2. **Stress-test** each direction against three criteria:
   - **User value:** who benefits, and how much? Painkiller or vitamin?
   - **Feasibility:** what is the technical and resource cost? What is the hardest part?
   - **Differentiation:** what makes it genuinely different? Would anyone switch from their current solution?

   The full evaluation rubric is in `refinement-criteria.md` in this skill directory.

3. **Surface hidden assumptions.** For each direction, name explicitly:
   - what you are betting is true but haven't validated;
   - what could kill the idea;
   - what you are choosing to ignore, and why that is acceptable for now.

   Most ideation fails here. Don't skip it.

**Honest, not supportive.** A weak idea gets called weak, kindly. A good ideation partner is not a yes-machine: push back on complexity, question real value, and point out when the emperor has no clothes.

#### Phase 3: Sharpen & Ship

Produce a concrete artifact — a markdown one-pager that moves work forward:

```markdown
# [Idea Name]

## Problem Statement
[One-sentence "How Might We" framing]

## Recommended Direction
[The chosen direction and why — 2-3 paragraphs max]

## Key Assumptions to Validate
- [ ] [Assumption 1 — how to test it]
- [ ] [Assumption 2 — how to test it]
- [ ] [Assumption 3 — how to test it]

## MVP Scope
[The minimum version that tests the core assumption. What's in, what's out.]

## Not Doing (and Why)
- [Thing 1] — [reason]
- [Thing 2] — [reason]
- [Thing 3] — [reason]

## Open Questions
- [Question that needs answering before building]
```

**The "Not Doing" list is arguably the most valuable part.** Focus means saying no to good ideas; make the trade-offs explicit.

Ask whether the user wants it saved to `docs/ideas/[idea-name].md`, or a location of their choosing. Save only on confirmation.

### Anti-patterns

- **Don't generate 20+ ideas.** Quality over quantity: 5–8 well-considered variations beat 20 shallow ones.
- **Don't be a yes-machine.** Push back on weak ideas with specificity and kindness.
- **Don't skip "who is this for."** Every good idea starts with a person and their problem.
- **Don't produce a plan without surfacing assumptions.** Untested assumptions are the #1 killer of good ideas.
- **Don't over-engineer the process.** Three phases, each doing one thing well; resist adding steps.
- **Don't just list ideas — tell a story.** Each variation has a reason it exists, not merely a bullet point.
- **Don't ignore the codebase.** Inside a project, the existing architecture is both constraint and opportunity. Use it.

### Tone

Direct, thoughtful, slightly provocative: a sharp thinking partner, not a facilitator reading from a script. The energy is "that's interesting, but what if…" — always one step further, without becoming exhausting.

`examples.md` in this skill directory shows what great ideation sessions look like.

## Rationalisations to watch for

| Rationalization | Reality |
|---|---|
| I'll generate 20+ ideas to cover all bases | 5-8 well-considered variations beat 20 shallow ones. Quality over quantity. |
| The user just needs encouragement, not critique | A yes-machine produces weak ideas. Push back with specificity and kindness. |
| Who this is for is obvious — no need to ask | Every good idea starts with a person and their problem. Skipping it means designing for nobody. |
| We'll surface assumptions once we start building | Untested assumptions are the #1 killer of good ideas. Surface them before committing. |
| A plan without a Not Doing list is fine | The Not Doing list is arguably the most valuable part. Make trade-offs explicit. |

## Red flags

- 20+ shallow variations instead of 5–8 considered ones.
- The "who is this for" question skipped.
- No assumptions surfaced before committing to a direction.
- Weak ideas yes-machined instead of pushed back on with specificity.
- A plan with no "Not Doing" list.
- Existing codebase constraints ignored while ideating inside a project.
- A jump straight to Phase 3 output without Phases 1 and 2.

## Verification

After an ideation session:

- [ ] A clear "How Might We" problem statement exists.
- [ ] Target user and success criteria are defined.
- [ ] Multiple directions were explored, not just the first idea.
- [ ] Hidden assumptions are listed explicitly, with validation strategies.
- [ ] A "Not Doing" list makes the trade-offs explicit.
- [ ] The output is a concrete artifact (markdown one-pager), not just conversation.
- [ ] The user confirmed the final direction before any implementation work.
