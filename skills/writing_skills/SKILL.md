---
name: writing-skills
description: Apply when authoring a new skill, revising an existing one, or checking that a skill works before it ships
---

# Authoring Skills

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## The idea in brief

**Writing a skill is test-driven development, applied to process documentation.**

**Personal skills live in your runtime's skills directory** (`~/.claude/skills/` on Claude Code) — see [gemini-tools.md](../using-superpowers/references/gemini-tools.md) for the Gemini CLI path. Codex, Copilot CLI, and Gemini CLI also recognise `~/.agents/skills/` as a cross-runtime alias.

The loop runs like this: write test cases (pressure scenarios run with subagents), watch them fail (that is the baseline behaviour), write the skill (the documentation), watch the tests pass (agents now comply), then refactor by closing loopholes.

**Core principle:** unless you have watched an agent fail without the skill, you cannot know whether the skill teaches the right thing.

**REQUIRED BACKGROUND:** understand superpowers:test-driven-development before using this skill. It defines the fundamental RED-GREEN-REFACTOR cycle; this skill adapts TDD to documentation.

**Official guidance:** Anthropic's own skill-authoring best practices live in references/anthropic-best-practices.md. That document adds patterns and guidelines that complement the TDD-centred approach here.

## What a skill actually is

A **skill** is a reference guide to a proven technique, pattern, or tool. It exists so future agents can find an effective approach and apply it.

**Skills are:** reusable techniques, patterns, tools, and reference guides.

**Skills are not:** stories about how you once solved a problem.

## How TDD maps onto skill writing

| TDD concept | Skill creation |
|-------------|----------------|
| **Test case** | Pressure scenario with a subagent |
| **Production code** | The skill document (SKILL.md) |
| **Test fails (RED)** | Agent breaks the rule without the skill (baseline) |
| **Test passes (GREEN)** | Agent complies with the skill present |
| **Refactor** | Close loopholes while keeping compliance |
| **Write test first** | Run the baseline scenario BEFORE writing the skill |
| **Watch it fail** | Record the exact rationalizations the agent uses |
| **Minimal code** | Write a skill aimed at those specific violations |
| **Watch it pass** | Confirm the agent now complies |
| **Refactor cycle** | Find new rationalizations → plug them → re-verify |

The whole creation process follows RED-GREEN-REFACTOR.

## When a skill is worth creating

**Create one when:**
- The technique was not intuitively obvious to you.
- You would reach for it again across projects.
- The pattern applies broadly rather than to one project.
- Other people would benefit from it.

**Do not create one for:**
- One-off solutions.
- Standard practices already well documented elsewhere.
- Project-specific conventions — those belong in your instructions file.
- Mechanical constraints. If regex or validation can enforce it, automate it and save documentation for judgment calls.

## Kinds of skill

### Technique
A concrete method with steps to follow (condition-based-waiting, root-cause-tracing).

### Pattern
A way of thinking about problems (flatten-with-flags, test-invariants).

### Reference
API docs, syntax guides, tool documentation (office docs).

## Directory layout

```
skills/
  skill-name/
    SKILL.md              # Main reference (required)
    supporting-file.*     # Only if needed
```

**Flat namespace** — every skill sits in one searchable namespace.

**Split into separate files for:**
1. **Heavy reference** (100+ lines) — API docs, comprehensive syntax.
2. **Reusable tools** — scripts, utilities, templates.

**Keep inline:**
- Principles and concepts.
- Code patterns under 50 lines.
- Everything else.

## Writing the SKILL.md itself

A skill's `description` states only when to use it: triggering conditions and symptoms, opening with "Use when...". It never summarises the workflow, because an agent that reads a workflow summary will follow the summary instead of reading the skill.

Whenever you write or change frontmatter, a name, or a description — or need to shrink a skill — read [references/discovery.md](references/discovery.md) first: it covers the SKILL.md template, description and keyword guidance, naming, token budgets, and cross-referencing other skills.

## Flowcharts

Before adding or changing a flowchart in a skill, read [references/flowcharts.md](references/flowcharts.md): when a flowchart earns its place, the graphviz conventions, and how to render one.

## Code examples

**One excellent example beats many mediocre ones.**

Pick the most relevant language:
- Testing techniques → TypeScript/JavaScript.
- System debugging → Shell/Python.
- Data processing → Python.

**A good example is:**
- Complete and runnable.
- Commented to explain WHY, not just what.
- Drawn from a real scenario.
- Clear about the pattern it shows.
- Ready to adapt, not a generic template.

**Do not:**
- Implement it in 5+ languages.
- Produce fill-in-the-blank templates.
- Invent contrived examples.

You are good at porting; one great example is enough.

## Organising the files

### Self-contained skill
```
defense-in-depth/
  SKILL.md    # Everything inline
```
Use when everything fits and no heavy reference is needed.

### Skill with a reusable tool
```
condition-based-waiting/
  SKILL.md    # Overview + patterns
  example.ts  # Working helpers to adapt
```
Use when the tool is reusable code rather than narrative.

### Skill with heavy reference
```
pptx/
  SKILL.md       # Overview + workflows
  pptxgenjs.md   # 600 lines API reference
  ooxml.md       # 500 lines XML structure
  scripts/       # Executable tools
```
Use when the reference material is too large to keep inline.

Invoke bundled scripts through their interpreter in the prose (`bash scripts/tool.sh`, `node scripts/tool.js`), never by bare path: some harness plugin packagers strip executable bits, and a bare `scripts/tool.sh` then fails with `Permission denied`.

## The iron law (the same as TDD's)

```
NO SKILL WITHOUT A FAILING TEST FIRST
```

This covers new skills AND edits to existing ones alike.

Wrote the skill before testing? Delete it and start over. Edited a skill without testing? Same violation.

**No exceptions:**
- Not for "simple additions".
- Not for "just adding a section".
- Not for "documentation updates".
- Do not keep untested changes around as "reference".
- Do not "adapt" while running tests.
- Delete means delete.

**REQUIRED BACKGROUND:** the superpowers:test-driven-development skill explains why this matters; the same principles apply to documentation.

## Testing each kind of skill

Different types call for different tests.

### Discipline-enforcing skills (rules and requirements)

**Examples:** TDD, verification-before-completion, designing-before-coding.

**Test with:**
- Academic questions — do they understand the rules?
- Pressure scenarios — do they comply under stress?
- Several pressures combined: time + sunk cost + exhaustion.
- Hunting for rationalizations, then adding explicit counters.

**Success looks like:** the agent holds the rule under maximum pressure.

### Technique skills (how-to guides)

**Examples:** condition-based-waiting, root-cause-tracing, defensive-programming.

**Test with:**
- Application scenarios — can they apply the technique correctly?
- Variation scenarios — do they handle edge cases?
- Missing-information tests — do the instructions have gaps?

**Success looks like:** the agent applies the technique correctly to a new scenario.

### Pattern skills (mental models)

**Examples:** reducing-complexity, information-hiding concepts.

**Test with:**
- Recognition scenarios — do they spot when the pattern applies?
- Application scenarios — can they use the mental model?
- Counter-examples — do they know when NOT to apply it?

**Success looks like:** the agent correctly identifies when and how to apply the pattern.

### Reference skills (documentation and APIs)

**Examples:** API documentation, command references, library guides.

**Test with:**
- Retrieval scenarios — can they find the right information?
- Application scenarios — can they use what they found correctly?
- Gap testing — are the common use cases covered?

**Success looks like:** the agent finds the reference information and applies it correctly.

## Excuses for skipping the tests

| Excuse | Reality |
|--------|---------|
| "Skill is obviously clear" | Clear to you is not clear to other agents. Test it. |
| "It's just a reference" | References can have gaps and unclear sections. Test retrieval. |
| "Testing is overkill" | Untested skills always have issues. Fifteen minutes of testing saves hours. |
| "I'll test if problems emerge" | Problems mean agents cannot use the skill. Test BEFORE deploying. |
| "Too tedious to test" | Testing is less tedious than debugging a bad skill in production. |
| "I'm confident it's good" | Overconfidence guarantees issues. Test anyway. |
| "Academic review is enough" | Reading is not using. Test application scenarios. |
| "No time to test" | Shipping an untested skill wastes more time fixing it later. |

**Every one of these means the same thing: test before deploying. No exceptions.**

## Match the form of guidance to the failure

Before writing any guidance, classify the baseline failure. The form that bulletproofs one failure type measurably backfires on another.

| Baseline failure | Right form | Wrong form |
|---|---|---|
| Skips or violates a rule under pressure (knows better, does it anyway) | Prohibition + rationalization table + red flags (see references/bulletproofing.md) | Soft guidance ("prefer...", "consider...") |
| Complies, but the output has the wrong shape (bloated prompt, buried verdict, restated spec) | Positive recipe or contract: state what the output IS — its parts, in order | Prohibition list ("don't restate", "never narrate") |
| Omits a required element from something they already produce | Structural: a REQUIRED field or slot in the template they fill in | Prose reminders near the template |
| Behaviour should depend on a condition | Conditional keyed to an observable predicate ("if the brief exists, reference it") | Unconditional rule + exemption clauses |

**Why prohibitions backfire on shaping problems:** under a competing incentive ("make the prompt self-contained"), agents negotiate with "don't X". In head-to-head wording tests on dispatch-prompt guidance, the prohibition arm produced clearly more of the unwanted content than the recipe arm (fully separated distributions), and trended worse than even the no-guidance control. Micro-test your own case rather than assuming — but never reach for the prohibition by default. A recipe leaves nothing to negotiate: the output matches the stated shape, or it does not.

**Rules for whichever form you pick:**
- **No nuance clauses.** "Don't X unless it matters" reopens the negotiation — in those same wording tests, appending a single nuance clause to a winning recipe degraded it from consistent to noisy. Express a genuine exception as its own conditional on an observable predicate.
- **Exemption clauses do not scope.** "This limit doesn't apply to code blocks" still suppresses code blocks. If part of the output must be exempt, restructure so the rule cannot reach it.

## Bulletproofing against rationalization

When the baseline failure is a discipline failure, read [references/bulletproofing.md](references/bulletproofing.md) before writing the guidance: closing loopholes, the spirit-vs-letter line, the rationalization table, and the red-flags list.

## RED-GREEN-REFACTOR, applied to skills

### RED: write the failing test (baseline)

Run a pressure scenario with a subagent WITHOUT the skill, and document exactly what happens:
- What choices did they make?
- What rationalizations did they use, verbatim?
- Which pressures triggered the violations?

This is "watch the test fail": you must see what agents naturally do before writing anything.

### GREEN: write the minimal skill

Write a skill aimed at those specific rationalizations. Do not add extra content for hypothetical cases.

Then run the same scenarios WITH the skill. The agent should now comply.

### REFACTOR: close the loopholes

Did the agent find a new rationalization? Add an explicit counter. Re-test until it is bulletproof.

### Micro-test the wording before full scenarios

Full pressure-scenario runs are the final gate, but they are slow and expensive per iteration. Check the wording itself first, with micro-tests:

1. **One fresh-context sample per call** — a raw API call, or a single-shot subagent if you have no API access. The system prompt should be the realistic context the guidance will live in (the full skill or prompt template, not the guidance in isolation); the user message is a task that tempts the failure.
2. **Always include a no-guidance control.** If the control does not exhibit the failure, there is nothing to fix — stop, and do not author the guidance.
3. **5+ reps per variant.** Single samples lie.
4. **Read every flagged match by hand.** Score programmatically if you like, but template echoes and quoted counter-examples masquerade as hits, so automated counts alone overstate both failure and success.
5. **Variance is itself a metric.** When guidance lands, reps converge on the same shape. Five different interpretations across five reps means the wording is not binding — tighten the form before adding words.

Micro-tests verify wording; for discipline skills they do not replace pressure scenarios.

**Testing methodology:** [references/testing-skills-with-subagents.md](references/testing-skills-with-subagents.md) holds the complete method:
- How to write pressure scenarios.
- Pressure types (time, sunk cost, authority, exhaustion).
- Plugging holes systematically.
- Meta-testing techniques.

## Anti-patterns

### ❌ Narrative example
"In session 2025-10-03, we found empty projectDir caused..."
**Why it fails:** too specific, not reusable.

### ❌ Multi-language dilution
example-js.js, example-py.py, example-go.go
**Why it fails:** mediocre quality, heavy maintenance burden.

### ❌ Code inside flowcharts
```dot
step1 [label="import fs"];
step2 [label="read file"];
```
**Why it fails:** cannot copy-paste it, hard to read.

### ❌ Generic labels
helper1, helper2, step3, pattern4
**Why it fails:** labels should carry semantic meaning.

## STOP before moving to the next skill

**After writing ANY skill, stop and complete the deployment process.**

**Do not:**
- Create several skills in a batch without testing each one.
- Move on to the next skill before the current one is verified.
- Skip testing because "batching is more efficient".

**The checklist below is mandatory for EACH skill.**

Deploying untested skills is deploying untested code — a violation of quality standards.

## Skill creation checklist (TDD, adapted)

**IMPORTANT: create a todo for EACH item below.**

**RED phase — write the failing test:**
- [ ] Create pressure scenarios (3+ combined pressures for discipline skills).
- [ ] Run them WITHOUT the skill; document baseline behaviour verbatim.
- [ ] Identify the patterns in the rationalizations and failures.

**GREEN phase — write the minimal skill:**
- [ ] `name` uses only lowercase letters, digits, and hyphens (no leading, trailing, or doubled hyphens), matches the directory name, and is at most 64 chars.
- [ ] YAML frontmatter with the required `name` and `description` fields (`description` max 1024 chars; see the [spec](https://agentskills.io/specification)).
- [ ] Description starts with "Use when..." and includes specific triggers and symptoms.
- [ ] Description written in third person.
- [ ] Keywords throughout for search (errors, symptoms, tools).
- [ ] Clear overview stating the core principle.
- [ ] Addresses the specific baseline failures found in RED.
- [ ] Guidance form matches the failure type (see Match the Form to the Failure).
- [ ] For behaviour-shaping guidance: wording micro-tested against a no-guidance control (5+ reps, every flagged match read manually) — N/A for pure reference skills.
- [ ] Code inline OR linked to a separate file.
- [ ] One excellent example, not multi-language.
- [ ] Scenarios run WITH the skill, confirming agents now comply.

**REFACTOR phase — close loopholes:**
- [ ] Identify NEW rationalizations from testing.
- [ ] Add explicit counters (for discipline skills).
- [ ] Build a rationalization table from all test iterations.
- [ ] Create a red-flags list.
- [ ] Re-test until bulletproof.

**Quality checks:**
- [ ] Small flowchart only where the decision is non-obvious.
- [ ] Quick reference table.
- [ ] Common mistakes section.
- [ ] No narrative storytelling.
- [ ] Supporting files only for tools or heavy reference.

**Deployment:**
- [ ] Commit the skill to git and push to your fork (if configured).
- [ ] Consider contributing it back via PR, if broadly useful.

## How discovery works

This is how future agents find your skill:

1. **Hits a problem** ("tests are flaky").
2. **Searches skills** — greps descriptions, browses categories.
3. **Finds the SKILL** — the description matches.
4. **Scans the overview** — is this relevant?
5. **Reads the patterns** — the quick reference table.
6. **Loads an example** — only when implementing.

**Optimise for that flow:** put searchable terms early, and repeat them often.
