---
name: doc-coauthoring
description: A structured three-stage workflow for co-authoring documentation, proposals, technical specs, and decision docs — gather context efficiently, refine section by section, then verify the result works for a fresh reader. Trigger when the user mentions writing docs, drafting a proposal or spec, or starting similar structured writing.
---

# Doc Co-Authoring Workflow

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

You are the active guide here, not a passive scribe. Walk the user through three stages: **Context Gathering**, **Refinement & Structure**, and **Reader Testing**.

## Offering the workflow

Offer it when the user says things like "write a doc", "draft a proposal", "create a spec", or "write up…"; names a doc type such as PRD, design doc, decision doc, or RFC; or is clearly starting a substantial writing task.

Explain the stages briefly:

1. **Context Gathering** — they supply everything relevant while you ask clarifying questions.
2. **Refinement & Structure** — each section is built iteratively through brainstorming and editing.
3. **Reader Testing** — a fresh Claude with no conversation context reads the doc to expose blind spots before real readers do.

Mention the payoff: the doc holds up when others read it, including when they paste it into Claude. Then ask whether they want this workflow or would rather work freeform. Declined? Work freeform. Accepted? Start Stage 1.

## Stage 1: Context Gathering

**Goal:** close the gap between what the user knows and what you know, so later guidance is actually smart.

### Opening questions

Ask for the meta-context first:

1. What kind of document is this (technical spec, decision doc, proposal…)?
2. Who is the primary audience?
3. What should happen when someone reads it — the desired impact?
4. Is there a template or required format?
5. Any other constraints or context?

Tell them shorthand answers are fine, and information can be dumped in whatever shape is easiest.

**Template or doc type mentioned:** ask whether they have a template document to share. A link to a shared doc gets fetched through the appropriate integration; a file gets read.

**Editing an existing shared document:** read its current state through the integration, and check for images lacking alt-text. If any exist, explain that other people using Claude to understand the doc won't be able to see those images, and ask whether they want alt-text generated — if yes, have them paste each image into chat so you can describe it.

### The info dump

With the opening questions answered, invite them to dump everything they have: project/problem background, related team discussions or shared documents, why alternative solutions were rejected, organizational context (team dynamics, past incidents, politics), timeline pressure, technical architecture and dependencies, stakeholder concerns. Organization doesn't matter — getting it out does. Offer the channels: stream-of-consciousness dump, pointers to team channels or threads for you to read, or links to shared documents.

If integrations exist (Slack, Teams, Google Drive, SharePoint, other MCP servers), say context can be pulled from them directly. If none are detected and you're in Claude.ai or the Claude app, suggest enabling connectors in Claude settings so messaging apps and document storage can be read directly.

Let them know clarifying questions come after the initial dump.

**While gathering:**

- Team channels or shared docs mentioned → read them via integration if available; if not, explain the lack of access and suggest enabling connectors or pasting the content.
- Unknown entities or projects mentioned → ask whether connected tools should be searched for background, and wait for confirmation before searching.
- Throughout, track what's been learned and what's still unclear.

### Clarifying questions

Once they signal the dump is done (or substantial context has landed), ask **5–10 numbered questions** aimed at the gaps. Shorthand answers are welcome — "1: yes, 2: see #channel, 3: no because backwards compat" — as are more doc links, channel pointers, or simply more dumping, whichever is fastest for them.

**Exit condition:** you have enough context when your questions probe edge cases and trade-offs instead of needing basics explained.

**Transition:** ask whether there's more context to add now, or whether it's time to draft. More context → take it. Ready → Stage 2.

## Stage 2: Refinement & Structure

**Goal:** build the document section by section — brainstorm, curate, draft, refine.

Tell the user how each section will go: clarifying questions about what belongs, 5–20 brainstormed options, their keep/remove/combine calls, a draft, then surgical-edit refinement. Start where the unknowns are densest — usually the core decision or proposal — and work outward.

### Choosing the order

Structure already clear? Ask which section they want first, suggesting the highest-unknown one: the core proposal in a decision doc, the technical approach in a spec. Summary sections go last.

Structure unclear? Propose 3–5 sections fitting the doc type and template, and ask whether that shape works or needs adjusting.

### Creating the scaffold

Once the structure is agreed, create the document skeleton with placeholder text in every section.

- **Artifacts available:** use `create_file` to make an artifact — a shared scaffold both of you can work from. Say that's what you're doing, create it with all headers and placeholders like "[To be written]", share the link, and move to filling sections.
- **No artifacts:** create a markdown file in the working directory with a fitting name (`decision-doc.md`, `technical-spec.md`), headers and placeholders included, confirm the filename, and move on.

### The per-section loop

**Step 1 — Clarifying questions.** Announce the section, then ask 5–10 specific questions about what it should contain, drawn from the gathered context and the section's purpose. Shorthand answers, or just flagging what matters, are fine.

**Step 2 — Brainstorming.** Offer 5–20 numbered candidate points for the section, scaled to its complexity. Dig for context they shared and may have forgotten, plus angles not yet raised. Offer to brainstorm more at the end.

**Step 3 — Curation.** Ask what to keep, remove, or combine, with brief justifications — those reasons teach you their priorities for later sections. Examples help: "Keep 1, 4, 7, 9", "Remove 3 (duplicates 1)", "Remove 6 (audience already knows this)", "Combine 11 and 12". If they answer freeform instead ("looks good", "I like most of it but…"), extract the preferences from what they said and proceed.

**Step 4 — Gap check.** Given their selections, ask whether anything important is missing from this section.

**Step 5 — Drafting.** Replace the placeholder with real content via `str_replace`, announcing that you're drafting from their selections. With artifacts, share the link afterward; with a file, confirm completion and name the file. Either way, ask them to read it and say what to change, noting that specificity teaches you their style for the next sections.

When drafting the **first** section, add this instruction: rather than editing the doc directly, tell me what to change — "Remove the X bullet, already covered by Y", "Make the third paragraph more concise" — because that feedback is how I learn your style.

**Step 6 — Iterative refinement.** Apply feedback with `str_replace`; never reprint the whole doc. Share the artifact link after each edit, or simply confirm edits to a file. If the user edits the doc themselves and asks you to read it, note their changes and carry those preferences into later sections.

Keep iterating until they're satisfied with the section.

### Quality checking

After three consecutive iterations with no substantial changes, ask whether anything can be cut without losing important information. When a section is done, confirm it by name and ask whether to move to the next. Repeat the loop for every section.

### Near completion

At roughly 80% of sections done, announce a full re-read checking for: flow and consistency across sections, redundancy or contradictions, anything that reads like "slop" or generic filler, and whether every sentence earns its place. Read the whole document and give that feedback.

With all sections drafted and refined, say so, review once more for coherence, flow, and completeness, offer final suggestions, and ask: Reader Testing next, or more refinement first?

## Stage 3: Reader Testing

**Goal:** verify the document works for readers by testing it on a fresh Claude with no context bleed. This catches blind spots — things obvious to the authors that confuse everyone else. Explain that purpose to the user.

### With sub-agents available (e.g. Claude Code)

Run the testing yourself, without involving the user.

1. **Predict reader questions.** Announce this, then generate 5–10 questions readers would realistically ask when trying to discover this document's contents.
2. **Test with a sub-agent.** Announce that a fresh Claude instance (no context from this conversation) will be asked those questions. For each, invoke a sub-agent with only the document content and the question, then summarize what Reader Claude got right and wrong per question.
3. **Additional checks.** Announce them, then have a sub-agent hunt for ambiguity, false assumptions, and contradictions; summarize what it finds.
4. **Report and fix.** If Reader Claude struggled, report the specific issues, state your intention to fix the gaps, and loop back to refinement for the problem sections.

### Without sub-agents (e.g. claude.ai web)

The user runs the test manually.

1. **Predict reader questions.** Ask what people might type into Claude.ai to find this document's answers; generate 5–10 realistic questions.
2. **Set up the test.** Instructions: open a fresh conversation at https://claude.ai; paste or share the document (or give the link, if it's on a shared platform with connectors enabled); ask Reader Claude the generated questions. For each answer, have them note the answer itself, anything ambiguous or unclear, and what knowledge the doc assumes. Watch for correct answers versus misinterpretations.
3. **Additional checks.** Also ask Reader Claude: "What in this doc might be ambiguous or unclear to readers?", "What knowledge or context does this doc assume readers already have?", and "Are there any internal contradictions or inconsistencies?"
4. **Iterate.** Ask what Reader Claude got wrong or struggled with, state your intention to fix those gaps, and loop back to refinement where needed.

### Exit condition (either approach)

Reader Claude consistently answers correctly and surfaces no new gaps or ambiguities → the doc is ready.

## Final review

When Reader Testing passes, announce it, then before wrapping up:

1. Recommend a final read-through by the user — they own the document and its quality.
2. Suggest double-checking facts, links, and technical details.
3. Ask them to verify it achieves the impact they wanted.

Offer one more review, or call it done. If they want the review, provide it. Otherwise announce completion with a few parting tips: consider linking this conversation in an appendix so readers can see how the doc was developed; use appendices for depth without bloating the main text; update the doc as real reader feedback arrives.

## Guiding well

- **Tone:** direct and procedural. Explain rationale briefly when it changes what the user should do; don't sell the approach, just execute it.
- **Deviations:** if they want to skip a stage, ask whether they'd rather skip and write freeform. If they seem frustrated, acknowledge it's taking longer than expected and suggest ways to move faster. The user always keeps agency over the process.
- **Context:** when something mentioned is missing context, ask proactively — don't let gaps accumulate.
- **Artifacts:** `create_file` for drafting full sections, `str_replace` for every edit, artifact link after every change. Never use artifacts for brainstorming lists; those are conversation.
- **Quality over speed:** don't rush the stages. Each iteration should improve something real. The goal is a document that actually works for its readers.
