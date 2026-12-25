---
name: to-questionnaire
description: Convert a decision you cannot settle alone into a questionnaire for the person who can.
disable-model-invocation: true
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

When the user cannot answer something alone, turn it into a **questionnaire**: a Markdown document handed to one person, to complete asynchronously or together in a meeting. The recipient holds knowledge the user lacks; the document's job is to draw it out.

**Interrogate the send, not the subject.** Question the user only about the _send_ — the part they can always answer: who receives it, and what must come back. The document's questions then aim at the **gap** between the recipient's knowledge and the user's need.

1. **Who receives it?** In one exchange, establish the recipient's role, expertise, and relationship to the user. That sets the tone and how much context the document must carry. Done when you know who they are and what they know that the user does not.

2. **What must come back?** In one exchange, pin down the specific decisions or facts the user cannot resolve alone and needs from this person. Done when you have a concrete list of what the user must be able to do or decide afterwards.

3. **Write it.** Draft questions targeting the gap identified in steps 1–2, following the structure below. Save to `to-questionnaire-<slug>.md` in the current directory (slug from the topic) and report the path. Done when the file exists and every item from step 2 is covered by a question.

## Document structure

Frame it as a **discovery questionnaire**: the user lacks context, the recipient holds it. Order questions most-important-first — asynchronous replies may only get one pass — and group them under `##` theme headings once there are more than a handful. Use this template:

<questionnaire-template>

# <Questionnaire title>

**Purpose:** why this questionnaire exists and the decision riding on it.

**From:** <the user>, **To:** <the recipient>, **How your answers will be used:** <where they go>

## Context

One paragraph orienting a recipient who was not inside the user's head. Enough to answer well, not a page.

## How to answer

Deadline and rough effort. Partial answers and "I don't know" are useful: flag anything you are unsure of rather than skipping it.

## <Theme heading>

One `##` section per theme, questions most-important-first. Each question carries a single idea, never a compound one, with an answer stub directly beneath, and a one-line _why this matters_ only where the question could be misread or invite a throwaway answer.

<question-example>
### What load is the system expected to handle at launch?

_Why this matters: it decides whether we provision for burst traffic now or defer it._

>
</question-example>

## Anything else?

A closing catch-all: anything we did not ask that we should know?

</questionnaire-template>
