---
name: grilling
description: Put the user through a searching interview about a plan, decision, or idea. Use it when they want their thinking stress-tested, or reach for any 'grill' phrasing.
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Interview the user hard, and keep going until understanding is genuinely shared. Picture the subject as a **design tree**: each decision branches into the decisions hanging off it.

Work the tree in **rounds**. The **frontier** is the set of decisions whose prerequisites are already settled — the questions askable _now_, without guessing at answers not yet heard. One round asks the whole frontier: every question numbered, each with your recommended answer. Then wait for the user's answers before the next round.

A round is formatted like this:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Phrase each question so that "yes" accepts the recommended answer.

Every answered round reshapes the tree: settled decisions push the frontier outward and unblock the questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Facts are your job to find, never the user's to supply. When a frontier question needs a fact from the environment (filesystem, tools, and the like), send a sub-agent with a fresh context window to find it; never ask the user for anything you could look up yourself. Decisions, by contrast, are the user's: put each one to them and wait.

The session ends when the frontier is empty — every branch of the design tree visited, every fact looked up, nothing left silently assumed. Nothing is acted on until the user confirms that shared understanding has been reached.
