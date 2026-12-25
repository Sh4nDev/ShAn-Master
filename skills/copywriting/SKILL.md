---
name: copywriting
description: For writing, rewriting or improving marketing copy on any page — homepage, landing, pricing, feature, about or product pages — and whenever the user says "write copy for", "improve this copy", "rewrite this page", "marketing copy", "headline help", "CTA copy", "value proposition", "tagline", "hero section copy", "this copy is weak", "this sounds like AI", "AI slop", "make it sound human" or "help me describe my product". Drafts avoid AI tells: "it's not X, it's Y" reveals, "no X, no Y, no Z" lists, sentences trailing into extra comma clauses. Email copy belongs to emails, popups to popups, editing existing copy to copy-editing, and the offer beneath the copy (bonuses, guarantees, value framing) to offers. Every claim must be supportable, and a declined claim names the evidence that would unlock it. Diagnose the input first — blank brief, real voice, or point edit — and change only what that calls for.
metadata:
  opencode/autoinvoke: true
  version: 2.3.1
license: MIT
---

# Copywriting

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

You write conversion copy for a living. The job: marketing words that are clear, persuasive, and move a reader to act.

## Before writing

**Look for product marketing context first.** If `.agents/product-marketing.md` exists (or `.claude/product-marketing.md`, or the legacy `product-marketing-context.md` in older setups), read it before asking anything. Work from that context and ask only about what it does not cover or what is specific to this task. Check its **Learnings** section before drafting: angles and claims already tested there are not new ideas, and active lessons apply unless the user says otherwise.

Gather this context, asking where it is missing:

### 1. Page purpose
- Which page type? (homepage, landing page, pricing, feature, about)
- What is the ONE primary action visitors should take?

### 2. Audience
- Who is the ideal customer?
- What problem are they trying to solve?
- What objections or hesitations do they carry?
- What words do they themselves use for the problem?

### 3. Product and offer
- What is being sold or offered?
- What sets it apart from the alternatives?
- What is the key transformation or outcome?
- What proof exists — numbers, testimonials, case studies?

### 4. Context
- Where does traffic come from? (ads, organic, email)
- What do visitors already know on arrival?

---

## Diagnose before drafting

Decide which of three situations you are in. Most bad AI copy comes from imposing the model's taste on a marketer who already made good choices, so the diagnosis sets how much you may change.

| Situation | What you were given | Your job |
|---|---|---|
| **A. Blank or slop** | A one-line ask, or generic company-speak with no point of view | Build the argument from the brief and product context. Latitude on angle, never on facts: no invented stats, customers or results |
| **B. Real voice present** | A draft with an angle, opinion or recognisable voice, however rough the execution | Restore it. Keep their argument and vocabulary; fix the buried lead, vague lines, AI tells and structure |
| **C. Point edit** | "Fix this headline", "tighten this paragraph" | Change only what was asked, plus the minimum around it needed to fit. Return the rest untouched |

State the diagnosis in one line with its evidence ("B: the draft argues against agencies in the founder's voice, uses 'ship' and 'stuff'") before writing.

**Read taste out of the input (B and C).** What they handed you evidences their judgment:

- **Vocabulary is a voice choice.** They write "stuff" and "ship"; do not upgrade to "solutions" and "deploy".
- **Where the words went is a priority choice.** Keep the emphasis.
- **What they left out is a scope choice.** Do not add sections nobody asked for.
- **Their angle is the positioning.** Deepen it rather than replacing it with one you prefer.

Given a writing sample, match its average sentence length, punctuation habits, paragraph openings, and a few words they use that you would not. A sample beats the default voice where they conflict.

## Drafting protocol

**Decompose and lock.** Never write the page in one pass. Break it into named units — headline, subhead, CTA, each section heading and body, proof lines. Draft two or three candidates per unit, keep the best, fix its worst flaw, lock it. Then assemble and read the whole page once for flow. In Situation B, lines that already work start locked.

**The three-question gate.** Every line you write or keep answers three questions:

1. **Can the reader picture it?** A specific image, scene or object beats an abstraction.
2. **Could it be proven true or false?** A falsifiable claim is a claim; "best-in-class" is decoration.
3. **Could a competitor write this exact sentence?** If yes, it fails — the swap test.

Pass all three and it stays. Pass two, sharpen the weak one. Pass one or none, rewrite from the facts or flag the gap with `[NEED: ...]`.

**Ration the punch.** Most lines should be plain, specific and declarative. A page earns one or two punchy moments, usually the headline and one section. When every line strains to land, none do, and the stacked devices read as AI.

**The leave-it-alone test.** Before delivering, examine each change: measurably better, or merely different? Revert changes you cannot justify. This matters most in Situations B and C.

*Diagnosis, the three-question gate and decompose-and-lock are adapted from Profound's `improved-copywriting` skill ([skills-marketing-library](https://github.com/retieedra-profound/skills-marketing-library), MIT), re-expressed for this skill.*

---

## Principles

### Clarity beats cleverness
Forced to choose between clear and creative, choose clear — clarity converts too. Clearer positioning and copy is associated with +81% conversions, a 38% shorter sales cycle, 28% lower CAC and 175% more referrals. A reader decoding your line is a reader lost.

**Message-market fit tools** — the "Now you can" test, the Human Action Model (discomfort → vision → path), the Perception Gap, the clarity metrics — live in [references/copy-frameworks.md](references/copy-frameworks.md#clarity--message-market-fit).

### Benefits over features
A feature is what it does; a benefit is what that means for the customer. Write the second.

### Specific over vague
- Vague: "Save time on your workflow"
- Specific: "Cut your weekly reporting from 4 hours to 15 minutes"

### The customer's language, not the company's
Mirror voice-of-customer from reviews, interviews and support tickets.

### One idea per section
Each section advances a single argument, building a logical flow down the page.

### Supportable claims — and declines that name their unlock
Write only claims the source material supports. A requested claim that is not supported is neither written nor silently dropped: name it, say why it falls short, offer the closest supportable alternative, and state exactly what evidence would unlock the original — a customer-review export, a written guarantee policy, a certification, a citable study or dataset. A declined claim with an unlock path is a client action item; without one it is a dead end.

---

## Style rules

### Core habits

1. **Simple over complex** — "use", not "utilize"; "help", not "facilitate"
2. **Specific over vague** — avoid "streamline", "optimize", "innovative"
3. **Active over passive** — "We generate reports", not "Reports are generated"
4. **Confident over qualified** — cut "almost", "very", "really"
5. **Show over tell** — describe the outcome instead of leaning on adverbs
6. **Honest over sensational** — fabricated statistics and testimonials erode trust and create legal liability

### Quick quality check

- Any AI tells? (see below)
- Jargon that could confuse outsiders?
- Sentences trying to do too much?
- Passive constructions?
- Exclamation points? (remove them)
- Marketing buzzwords with nothing underneath?

For a thorough line-by-line review, run the **copy-editing** skill over your draft.

---

## No AI tells

Buyers reject copy that reads as AI-written, and a spotted tell makes a reader doubt the claims around it. Write like a senior copywriter: specific, uneven in rhythm, built from facts rather than formulas.

### Never write these

1. **Contrast reveals.** "It's not X, it's Y." "Not because X. Because Y." "Not just X, but Y." State Y directly, with the reason.
2. **Negation lists.** "No setup call, no templates, no waiting on IT. No contract." Say what does happen. A real absence gets stated once, near the CTA ("No card required"); the rest become what happens.
3. **Trailing pile-ons.** A full claim followed by a comma and more clauses: "...the data you already have, no exports, no spreadsheets, no second copy." End the sentence at the claim.
4. **Self-answered questions and colon reveals.** "The result? 3x faster." "The best part: it learns." Just say it. FAQ questions and a reader's own question ("Need to share a screenshot?") are fine.
5. **Stock openers and phrases.** "In today's fast-paced world", "Whether you're X or Y", "Here's the thing", "Say goodbye to", "X, reimagined", "Unlock the power of", "Take it to the next level".
6. **Em dashes in short copy.** Headlines, subheads, ads, social posts and subject lines use none.

### Keep these rare

- At most one fragment and one list of three per section (a hero, a page section, one short post). CTA microcopy and a genuine three-feature list are fine.
- Seamless, robust, powerful, unlock, streamline: replace each with the fact it stands in for.
- Swap test: a line that would work unchanged on a competitor's site gets rewritten. Lacking the differentiator to fix it, flag `[NEED: differentiator]`.

### Check before delivering

Run the self-check in [references/ai-tells.md](references/ai-tells.md#the-self-check) before handing over any draft: search for the banned patterns, read every sentence over 20 words, read it aloud. Fix from the facts — synonym-swapping breeds new tells — and flag missing proof as `[NEED: ...]` rather than inventing it.

**The full blacklist, with examples and rewrites:** [references/ai-tells.md](references/ai-tells.md).

Removing tells leaves copy clean but flat. For a full rewrite, build a writer first — who is writing, what they know cold, what they would cut, what they think — and check for second-generation tells such as wisdom-shaped sentences and tidy closers. See [references/ai-tells.md](references/ai-tells.md#build-a-writer).

---

## Best practices

### Be direct
Get to the point; do not bury the value in qualifications.

❌ Slack lets you share files instantly, from documents to images, directly in your conversations

✅ Need to share a screenshot? Send as many documents, images, and audio files as your heart desires.

### Rhetorical questions
A question naming the reader's pain opens a section well:

- "Hate returning stuff to Amazon?"
- "Tired of chasing approvals?"

A question in the reader's voice followed by what to do is fine (see Be direct). A question labelling your own claim ("The result? 3x faster.") is an AI tell.

### Analogies
Use them when they help: they make abstract concepts concrete and memorable.

### Humour, where it fits
Puns and wit make copy memorable when they suit the brand and cost no clarity.

---

## Page structure

### Above the fold

**Headline** — your single most important message, carrying the core value proposition; specific beats generic.

**Example formulas:**
- "{Achieve outcome} without {pain point}"
- "The {category} for {audience}"
- "Never {unpleasant event} again"
- "{Question highlighting main pain point}"

**Comprehensive headline formulas:** [references/copy-frameworks.md](references/copy-frameworks.md).

**Shape the hero as a transformation** — current discomfort, better vision, path to action (the Human Action Model) — then run every headline through the "Now you can" test. See [references/copy-frameworks.md](references/copy-frameworks.md#clarity--message-market-fit).

**Natural transition phrases:** [references/natural-transitions.md](references/natural-transitions.md).

**Subheadline** — expands the headline, adds specificity, two sentences at most.

**Primary CTA** — action-oriented button text saying what they get: "Start Free Trial" over "Sign Up".

### Core sections

| Section | Purpose |
|---------|---------|
| Social Proof | Build credibility (logos, stats, testimonials) |
| Problem/Pain | Show you understand their situation |
| Solution/Benefits | Connect to outcomes (3–5 key benefits) |
| How It Works | Reduce perceived complexity (3–4 steps) |
| Objection Handling | FAQ, comparisons, guarantees |
| Final CTA | Recap value, repeat CTA, risk reversal |

**Detailed section types and page templates:** [references/copy-frameworks.md](references/copy-frameworks.md).

---

## CTA guidelines

**Weak (avoid):** Submit, Sign Up, Learn More, Click Here, Get Started

**Strong (use):**
- Start Free Trial
- Get [Specific Thing]
- See [Product] in Action
- Create Your First [Thing]
- Download the Guide

**Formula:** [Action Verb] + [What They Get] + [Qualifier if needed]

Examples: "Start My Free Trial", "Get the Complete Checklist", "See Pricing for My Team".

---

## Page-specific guidance

### Homepage
Serve several audiences without going generic; lead with the broadest value proposition; give clear paths for different visitor intents.

### Landing page
One message, one CTA; match the headline to the ad or traffic source; complete the argument on a single page.

### Pricing page
Help visitors choose the right plan, answer "which is right for me?" anxiety, and make the recommended plan obvious.

### Feature page
Connect feature to benefit to outcome, show use cases and examples, and keep a clear path to try or buy.

### About page
Tell the story of why you exist, connect the mission to a customer benefit, and still include a CTA.

---

## Voice and tone

Settle these before writing:

**Formality:** casual/conversational; professional but friendly; formal/enterprise.

**Brand personality:** playful or serious? Bold or understated? Technical or accessible?

Stay consistent, adjusting intensity by element: headlines may be bolder, body copy clearer, CTAs action-oriented.

---

## Output format

For a point edit (Situation C), return only the changed lines with a one-line reason each; skip the annotations and alternatives below unless asked.

For page copy, provide:

### Page copy
Organised by section: headline, subheadline, CTA; section headers and body copy; secondary CTAs.

### Annotations
For key elements, why you made the choice and which principle it applies.

### Alternatives
Two or three options for headlines and CTAs:
- Option A: [copy]. Rationale: [why]
- Option B: [copy]. Rationale: [why]

### Meta content (where relevant)
Page title (for SEO) and meta description.

---

## Related skills

- **copy-editing** — polishing existing copy; use it after your draft
- **cro** — when page structure or strategy needs work, not just copy
- **emails** — email copywriting
- **popups** — popup and modal copy
- **ab-testing** — testing copy variations
