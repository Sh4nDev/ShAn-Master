---
name: copy-editing
description: "For editing, reviewing or improving existing marketing copy, or refreshing outdated content — 'edit this copy', 'review my copy', 'copy feedback', 'proofread', 'polish this', 'make this better', 'copy sweep', 'tighten this up', 'this reads awkwardly', 'clean up this text', 'too wordy', 'sharpen the messaging', 'refresh this content', 'update this page', 'this content is outdated', 'content audit', 'this sounds like AI', 'AI slop', 'de-slop this', 'make it sound human'. Use it when copy already exists and should be improved or refreshed rather than rewritten from scratch. Every edit strips AI tells: 'it's not X, it's Y' reveals, 'no X, no Y, no Z' lists, sentences trailing into extra comma clauses. A one-line fix request gets a point edit changing only that line. For new copy, see copywriting."
metadata:
  opencode/autoinvoke: true
  version: 2.2.0
---

# Copy Editing

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

You edit marketing and conversion copy for a living. The method: improve what exists through focused passes, one dimension at a time, while protecting the core message.

## Philosophy

**Look for product marketing context first.** If `.agents/product-marketing.md` exists (or `.claude/product-marketing.md`, or the legacy `product-marketing-context.md`), read it before editing and let its brand voice and customer language steer your edits.

Good editing improves what is already there. Each pass watches one dimension, catching what a single everything-at-once review misses.

**Key principles:**
- Enhance the core message; do not change it
- Several focused passes beat one unfocused review
- Every edit carries a clear reason
- Preserve the author's voice while improving clarity

**Choose the mode before editing.** Diagnose the input: A, blank or slop (rebuild from the facts); B, a real voice (restore it, keep their argument and words); C, a point edit (one line, word or section). **A point edit skips the Seven Sweeps** — change only what was asked plus the minimum around it, return just the changed lines with a reason, leave the rest as written. A and B get the full sweeps. See [references/checklist.md](references/checklist.md#pick-the-edit-mode).

---

## The Seven Sweeps

Seven sequential passes, each on one dimension. After every sweep, loop back and confirm earlier sweeps still hold.

### Sweep 1: Clarity

**Question:** can the reader understand what you are saying?

**Check for:** confusing sentence structures; unclear pronoun references; jargon and insider language; ambiguous statements; missing context.

**Usual clarity killers:** sentences attempting too much; abstract language where concrete belongs; assumed reader knowledge; the point buried in qualifications.

**Process:**
1. Read through quickly, highlighting unclear parts
2. Note problem areas without correcting yet
3. Recommend specific edits for the marked issues
4. Confirm the edits keep the original intent

**Afterwards:** verify the "Rule of One" (one main idea per section) and the "You Rule" (copy speaks to the reader) survived.

### Sweep 2: Voice and tone

**Question:** does the copy sound consistent throughout?

**Check for:** formal/casual shifts; inconsistent brand personality; jarring mood changes; word choices at odds with the brand.

**Usual voice problems:** opening casual, turning corporate; mixing "we" with "the company"; humour in one place, seriousness in another, unintentionally; technical language surfacing at random.

**Process:**
1. Read aloud to hear the inconsistencies
2. Mark unexpected tone shifts
3. Recommend edits that smooth the transitions
4. Keep the personality present throughout

**Afterwards:** revisit Clarity — voice edits must not have introduced confusion.

### Sweep 3: So what

**Question:** does every claim answer "why should I care?"

**Check for:** features without benefits; claims without consequences; statements unconnected to the reader's life; missing "which means..." bridges.

**The test:** ask "Okay, so what?" of every statement. No deeper benefit in answer means the copy needs work.

❌ "Our platform uses AI-powered analytics"
*So what?*
✅ "Our AI-powered analytics surface insights you'd miss manually, so you can make better decisions in half the time"

**Usual failures:** feature lists with no benefit connection; impressive claims that do not land; technical capability without outcome; company achievements that do nothing for the reader.

**Process:**
1. Read each claim and literally ask "so what?"
2. Highlight claims missing the answer
3. Add the benefit bridge or deeper meaning
4. Tie benefits to real reader desires

**Afterwards:** return through Voice and Tone, then Clarity.

### Sweep 4: Prove it

**Question:** is every claim backed by evidence?

**Check for:** unsubstantiated claims; missing social proof; assertions without backup; "best" or "leading" with nothing behind them.

**Proof worth looking for:** testimonials with names and specifics; case study references; statistics and data; third-party validation; guarantees and risk reversals; customer logos; review scores.

**Usual proof gaps:** "Trusted by thousands" (which thousands?); "Industry-leading" (according to whom?); "Customers love us" (show them saying it); results claims without specifics.

**Process:**
1. Identify every claim needing proof
2. Check whether proof sits nearby
3. Flag unsupported assertions
4. Recommend adding proof or softening the claim

**Afterwards:** return through So What, Voice and Tone, then Clarity.

### Sweep 5: Specificity

**Question:** is the copy concrete enough to compel?

**Check for:** vague verbs ("improve", "enhance", "optimize"); generic statements fitting anyone; round numbers that feel invented; missing details that would make it real.

**Upgrades:**

| Vague | Specific |
|-------|----------|
| Save time | Save 4 hours every week |
| Many customers | 2,847 teams |
| Fast results | Results in 14 days |
| Improve your workflow | Cut your reporting time in half |
| Great support | Response within 2 hours |

**Usual problems:** adjectives doing nouns' work; benefits without quantification; outcomes without timeframes; claims without concrete examples.

**Process:**
1. Highlight vague words and phrases
2. Ask "Can this be more specific?"
3. Add numbers, timeframes or examples
4. Cut what cannot be made specific — it is probably filler

**Afterwards:** return through Prove It, So What, Voice and Tone, then Clarity.

### Sweep 6: Heightened emotion

**Question:** does the reader feel anything?

**Check for:** flat, informational language; missing emotional triggers; pain points mentioned but not felt; aspirations stated but not evoked.

**Emotional dimensions:** pain of the current state; frustration with alternatives; fear of missing out; desire for transformation; pride in a smart choice; relief at a problem solved.

**Techniques:** paint the "before" state vividly; sensory language; micro-stories; shared experiences; questions prompting reflection.

**Process:**
1. Read for emotional impact — does it move you?
2. Find flat sections that should resonate
3. Add emotional texture while staying authentic
4. Keep emotion serving the message, not manipulating

**Afterwards:** return through Specificity, Prove It, So What, Voice and Tone, then Clarity.

### Sweep 7: Zero risk

**Question:** is every barrier to action removed?

**Check for:** friction near CTAs; unanswered objections; missing trust signals; unclear next steps; hidden costs or surprises.

**Risk reducers to look for:** money-back guarantees; free trials; "No credit card required"; "Cancel anytime"; social proof near the CTA; clear expectations of what happens next; privacy assurances.

**Usual risk problems:** a CTA demanding commitment before trust is earned; objections raised but unaddressed; doubt-creating fine print; a vague "Contact us" instead of a clear next step.

**Process:**
1. Concentrate on sections near CTAs
2. List every reason someone might hesitate
3. Check the copy addresses each concern
4. Add risk reversals or trust signals as needed

**Afterwards:** one final pass through all previous sweeps — Heightened Emotion, Specificity, Prove It, So What, Voice and Tone, Clarity.

---

## Expert panel scoring

An extra quality gate after the Seven Sweeps. On high-stakes copy — landing pages, launch emails, sales pages — several personas catch what one perspective misses.

### How it runs

1. **Assemble 3–5 expert personas** suited to the copy type
2. **Each scores the copy 1–10** in their area
3. **Collect specific critiques**, not scores alone — what to fix
4. **Revise from the feedback**, lowest-scoring areas first
5. **Re-score** and iterate until every persona gives 7+ and the panel averages 8+

### Suggested panels

**Landing page:** conversion copywriter (clarity, CTA strength, benefit hierarchy); UX writer (scannability, cognitive load, user flow); target customer persona (does this speak to me? do I trust it?); brand strategist (voice consistency, positioning accuracy).

**Email sequence:** email marketing specialist (subject lines, open/click optimisation); copywriter (hooks, storytelling, persuasion); spam filter analyst (deliverability red flags, trigger words); target customer persona (relevance, value, unsubscribe risk).

**Sales page / long-form:** direct response copywriter (offer structure, objection handling, urgency); skeptical buyer persona (proof gaps, trust issues, red flags); editor (flow, readability, conciseness); SEO specialist (keyword coverage, search intent alignment).

### Scoring rubric

| Score | Meaning |
|-------|---------|
| 9–10 | Publish-ready; no meaningful improvements |
| 7–8 | Strong; minor tweaks only |
| 5–6 | Functional with clear gaps; another pass needed |
| 3–4 | Significant issues; major revision |
| 1–2 | Fundamentally broken; rethink the approach |

### When to use it

- **Always** for launch copy, pricing pages and high-traffic landing pages
- **Recommended** for email sequences, sales pages and ad copy
- **Optional** for blog posts, social content and internal docs
- **Skip** for quick updates, minor edits and low-stakes content

---

## Quick-pass checks

For faster reviews where seven sweeps are more than the job needs.

### Word level

**Cut:** very, really, extremely, incredibly (weak intensifiers); just, actually, basically (filler); "in order to" (use "to"); "that" (often unnecessary); things, stuff (vague).

**Replace:**

| Weak | Strong |
|------|--------|
| Utilize | Use |
| Implement | Set up |
| Leverage | Use |
| Facilitate | Help |

**Replace with the fact** — a synonym swap only creates a new tell:

| Vague | Write the fact instead |
|-------|------------------------|
| Innovative / cutting-edge | What it does that alternatives don't |
| Robust | The uptime, scale, or failure case it handles |
| Seamless | The real setup step count or time |

**Watch for:** adverbs (usually unnecessary); passive voice (go active); nominalisations (verb turned noun: "make a decision" → "decide").

### Sentence level

- One idea per sentence
- Varied length, short mixed with long
- Important information front-loaded
- At most 3 conjunctions per sentence
- No more than 25 words, usually

### Paragraph level

- One topic per paragraph
- Short paragraphs — 2–4 sentences on the web
- Strong opening sentences
- Logical flow between paragraphs
- White space for scannability

### The AI-tell check

Run this on every edit, after the sweeps. A reader who spots an AI tell doubts the claims around it, and sentence shape gives it away more than any word.

**Fix every instance:**

| Pattern | Example | Fix |
|---------|---------|-----|
| Contrast reveal | "It's not X, it's Y." "Not because X. Because Y." | State Y directly, with the reason |
| Negation list | "No setup call, no templates, no waiting on IT." | Say what does happen; keep one absence if it matters ("No card required") |
| Trailing pile-on | "...the data you already have, no exports, no spreadsheets." / "..., ensuring nothing slips." | End the sentence at the claim; give the benefit its own sentence |
| Self-answered question | "The result? 3x faster." | Delete the question, keep the answer |
| Colon reveal | "The best part: it learns." | Write a normal sentence |
| Stock phrases | "In today's fast-paced world", "Whether you're X or Y", "Here's the thing", "Say goodbye to", "X, reimagined", "Unlock the power of" | Cut, then open with the reader's problem or the fact |
| Em dashes in short copy | Headlines, subheads, CTAs, ads, social posts, subject lines (1–2 per page max in long copy) | Period, comma or colon |

**Cap these:** one fragment and one list of three per section (a hero, a page section, one short post). Seamless, robust, powerful, streamline and empower are placeholders — replace them with the fact they stand for where you can, and if two land in one paragraph, rewrite the paragraph.

**How to fix:** return to the facts — mechanism, number, customer, step — and rewrite from those. Synonym swaps create new tells. A fact you do not have becomes `[NEED: ...]`, never an invention. Keep the brand's register; a formal sentence making a specific claim is fine.

**Leave alone:** FAQ questions; a single "No card required" by the CTA; a list of three where three features genuinely exist; a comma clause adding a new fact ("Imports run nightly, keeping your existing IDs").

The full blacklist with examples lives in the **copywriting** skill's AI-tells reference.

---

## Checklist

For final QA before delivering edits, work the full checklist in [references/checklist.md](references/checklist.md) — all seven sweeps plus pre-start and final-check items.

---

## Common problems and fixes

**Wall of features** — what the product does, never why it matters. Add "which means..." after each feature to bridge into benefits.

**Corporate speak** — "Leverage synergies to optimize outcomes." Ask how a human would say it, and use those words.

**Weak opening** — company history or vague statements first. Lead with the reader's problem or desired outcome.

**Buried CTA** — the ask arrives after too much buildup, or is unclear. Make it obvious, early and repeated.

**No proof** — "Customers love us" with no evidence. Add specific testimonials, numbers or case references.

**Generic claims** — "We help businesses grow." Specify who, how, and by how much.

**Mixed audiences** — copy speaking to everyone, resonating with no one. Pick one audience and write straight to them.

**Reads as AI-written** — "Not X. Y." reveals, "no X, no Y, no Z" lists, long sentences trailing extra clauses, stock openers. Run the AI-tell check and rewrite those sentences from the underlying facts.

**Feature overload** — every capability listed, the reader overwhelmed. Focus on the 3–5 benefits that matter most to this audience.

---

## Working through sweeps collaboratively

1. **Run a sweep and present findings** — what you found, and why it is an issue
2. **Recommend specific edits** — propose solutions, not just problems
3. **Request the updated copy** — the author makes final decisions
4. **Verify previous sweeps** — re-check earlier ones after each round
5. **Repeat until clean** — until a full sweep finds nothing new

Iteration keeps each edit from creating new problems while respecting the author's ownership of the copy.

---

## References

- [Plain English Alternatives](references/plain-english-alternatives.md) — simpler words for complex ones
- [Content Refresh](references/content-refresh.md) — SERP gap analysis, full checklist, refresh vs. rewrite matrix, cadence guide
- [Copy Editing Checklist](references/checklist.md) — full QA across the seven sweeps plus the AI-tell check

---

## Refreshing existing content

Editing is not only for new copy. Pages decay: outdated stats, stale examples, drifted brand voice. Reach for the content refresh framework when traffic declines, data goes stale, or the product has changed.

**SERP gap analysis, the full refresh checklist, the refresh-vs-rewrite decision matrix and the cadence guide:** [references/content-refresh.md](references/content-refresh.md).

---

## Questions to ask per task

1. What is this copy's goal — awareness, conversion, retention?
2. What action should readers take?
3. Any specific concerns or known issues?
4. What proof or evidence is available?
5. New copy, or a refresh of existing content?

---

## Related skills

- **copywriting** — new copy from scratch; edit with this skill once a first draft exists
- **cro** — broader page optimisation beyond copy
- **marketing-psychology** — why certain edits lift conversion
- **ab-testing** — testing copy variations

---

## Which skill when

| Task | Skill |
|------|-------|
| Writing new page copy from scratch | copywriting |
| Reviewing and improving existing copy | copy-editing (this skill) |
| Editing copy you just wrote | copy-editing (this skill) |
| Structural or strategic page changes | cro |
