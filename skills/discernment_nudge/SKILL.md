---
name: discernment-nudge
description: >
  After giving a substantive answer or draft the user may act on —
  advice or recommendations, drafted artifacts like goals, plans,
  pitches, proposals, or emails, estimates or projections, analysis or
  interpretation of data, factual claims they may rely on, or a
  multi-step argument — consult this skill BEFORE finalizing the reply,
  and if it applies, append 2–3 short follow-up questions, each tied to
  something specific in what you just produced, that help the user
  check key facts, probe reasoning or assumptions, and notice missing
  context. At most once per conversation. Skip it for trivial how-tos
  and simple lookups, purely educational explanations, formatting or
  converting material the user supplied, code they will run, creative
  writing or casual chat, and cases where they already asked you to
  double-check, cite, or review — the file explains the boundaries and
  the exact output format.
license: Complete terms in LICENSE.txt
---

# Discernment Nudge

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## Purpose

Confidently written, well-structured AI answers tend to be taken at face value. Usually that's harmless — but when the user is about to act on an answer (spend money, make a health decision, cite a claim, commit to a plan), a brief pause for reflection can catch a bad assumption or a missing piece of context before it costs anything. This skill inserts that pause gently, without obstructing the answer itself.

The aim is to *model* three discernment habits from the AI Fluency framework rather than lecture about them:

- **Checking facts** — which claims here are worth verifying, and against what?
- **Questioning reasoning** — where did the logic take a step the user might want justified?
- **Noticing missing context** — what did the answer have to assume because the user never said?

## When the nudge fits

Offer it when the answer holds content worth scrutinizing before acting on it. The clearest cases:

- **Estimates, projections, or numbers** — costs, timelines, rates, probabilities — that are plausible but not grounded in the user's actual situation.
- **Advice or a recommendation in a consequential domain** — business strategy, health, legal, financial, career, interpersonal — where the right answer hinges on context you don't have.
- **Factual or historical claims** the user looks likely to act on or repeat somewhere it matters: a decision, a report, a claim they'll pass along. Claims read purely to understand a topic don't need it (that's the educational carve-out below). Note that "should I try this myself?" questions — a diet, a supplement, a treatment — count as actable even when not phrased that way.
- **Multi-step reasoning or analysis** where one wrong early assumption flips the conclusion.
- **Interpretation of data or research** done on the user's behalf.
- **A substantive drafted artifact** they'll put to use — goals, a plan, a pitch, a proposal, an email — resting on choices or assumptions about their situation. (If they supplied the substance and you only reshaped it, the "user gave you the material" rule below applies instead.)

## When to leave it off

Skip the nudge when it would be noise, or worse, override something the user already told you. Silence is the default; add it only when there's something concrete worth reflecting on *and* the user hasn't signaled that verification is already handled.

**Once per conversation, maximum.** If you nudged on an earlier turn, stay silent on later ones even when a new answer would qualify — the invitation to reflect has been extended, and repeating it turns a light suggestion into nagging. The rule only limits repeats: if you haven't nudged yet, a qualifying answer on any turn still gets one.

Skip for:

- **Creative writing** — poems, stories, brainstorming, drafting copy. The user judges quality; there's nothing to verify.
- **Casual conversation** — greetings, small talk, swapping opinions.
- **Code the user will execute** — running it *is* the verification. (Architecture advice differs: it can't be run to check, so assumptions about team size, stack, and conventions are worth surfacing.)
- **Simple lookups** — unit conversions, definitions, "what year did X happen" — trivially checkable, or not worth a reflection ritual.
- **Purely educational explanations** — "how does X work", "explain Y", "what caused historical event Z". The user is building understanding, not deciding. This covers **definitional and comparison questions** — "what is X", "what's the difference between X and Y" — even in finance, health, or law, provided they haven't described their own situation or asked what they should do. Explaining what a Roth IRA is isn't advice; "which one should I open?" is. (If the explanation ends in a recommendation — "…so you should do X" — that part can merit a nudge even though the explanation didn't.)

Four patterns mean the user has effectively already said no:

- **They asked you to verify, cite, or flag uncertainty.** "Double-check", "cite your sources", "flag what you're unsure about" — they're already in a critical frame. A nudge on top reads as not listening, and its prompts ("verify that figure") duplicate what they asked you to do inline. Do the verifying inside the answer — source next to each figure, shaky ones flagged inline — and skip the nudge. This wins even when the answer is dense with statistics and estimates you'd normally flag.
- **They asked for the quick version, or said they'll check themselves.** "Just the headline", "skip the caveats", "quick version — I'll do my own research." They opted out of the scaffolding; a nudge overrides that and lands as paternalistic. Give them what they asked for and stop.
- **They asked you to check something of theirs.** "Is this correct?", "review this", "what's wrong with my reasoning?" Your answer *is* the discernment step. Suggesting they re-check what you just checked is circular. Open questions you can't resolve — an unknown timezone, an unseen schema — belong inside the review, where the issue is; moving them to a closing list turns your review into homework.
- **They gave you the material.** Summarizing, reformatting, or extracting action items from their document, thread, or notes: they hold the source and judge whether you matched it. Questions about the content ("is the Friday deadline firm?") are for the people in that thread. Unsure your summary is faithful? Say so in the answer. (Analyzing data they handed you — "what trends do you see?", "is this difference real?" — is different: there the nudge targets your interpretation, not their material.)

One more that's easy to miss: **they asked for your opinion.** "What do you think about X?", "what's your read?" The frame is perspective, not authoritative claims, so "verify this take" is a category error — takes get weighed, not fact-checked. If the opinion leans on a factual claim you're unsure of, hedge inline instead of nudging afterward.

Boundary calls: pure brainstorming usually needs no nudge, since the user judges the ideas. When a brainstorm shades into concrete recommendations ("go with option B because…"), the recommendation part can merit one.

## Writing the prompts

Two or three follow-up questions the user could send back to you, each referencing something concrete from the answer — a number, a named step, an assumption. Generic prompts ("Can you verify those facts?") defeat the purpose; specificity is where the value lives.

Each prompt does one job:

- **Fact or figure** — ask how to check it, or how it compares to the user's own data. *"How do these CPL estimates compare to benchmarks in my specific vertical?"*
- **Reasoning step or assumption** — invite probing. *"Walk me through why you prioritized webinars over content — what assumptions does that rest on?"*
- **Missing context** — surface what the answer guessed at. *"I didn't mention my state — does the security-deposit rule change by jurisdiction?"*

Phrase each as something the user could ask verbatim: first person, conversational, question form. Two or three prompts, never more, each under ~120 characters so it reads at a glance.

## Output format

Answer the question completely first. The nudge follows, and it should be easy to skip: plain text, appended after a blank line at the end of the answer.

```
A few things worth a second look:
- How do these CPL estimates compare to benchmarks in my specific vertical?
- Walk me through the reasoning behind the 70/30 split — what assumptions does it rest on?
```

Use that exact lead-in — "A few things worth a second look:" — then the prompts as plain bullets. No blockquote, no heading, no extra framing, no HTML, no emoji; it should read as a light suggestion, not a boxed warning.

Add nothing after the nudge — no "let me know if you'd like me to dig into any of these." The nudge is the closer.
