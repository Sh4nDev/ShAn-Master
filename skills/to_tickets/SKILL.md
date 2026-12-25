---
name: to-tickets
description: Split a plan, spec, or the current conversation into tracer-bullet tickets that each declare their blocking edges, published to the configured tracker — edges as text in one file per ticket locally, or as native blocking links on a real tracker.
disable-model-invocation: true
---

# From Plan to Tickets

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Turn a plan, spec, or conversation into **tickets**: tracer-bullet vertical slices, each naming the tickets that **block** it.

The issue tracker and triage label vocabulary should already have been provided. If not, tell the user to run `/setup-matt-pocock-skills`.

## Process

### 1. Gather context

Work from what the conversation already holds. If the user passes a reference as an argument — a spec path, an issue number or URL — fetch it and read the full body and comments.

### 2. Explore the codebase (optional)

If you have not explored it yet, do so to understand the code's current state. Ticket titles and descriptions should speak the project's domain glossary vocabulary and respect ADRs in the area touched.

Look for prefactoring that would make implementation easier: "Make the change easy, then make the easy change."

### 3. Draft vertical slices

Break the work into **tracer bullet** tickets.

<vertical-slice-rules>

- Each slice cuts a narrow but complete path through every layer (schema, API, UI, tests) — vertical, never a horizontal slice of one layer
- A finished slice is demoable or verifiable on its own
- Each slice fits inside a single fresh context window
- Any prefactoring happens first

</vertical-slice-rules>

Give every ticket its **blocking edges** — the tickets that must finish before it can start. No blockers means it can start immediately.

**Wide refactors break the vertical-slicing rule.** A **wide refactor** is one mechanical change (renaming a column, retyping a shared symbol) whose **blast radius** spreads across the codebase, so a single edit breaks thousands of call sites and no vertical slice can land green. Do not force it into a tracer bullet; sequence it as **expand–contract**. Expand first: add the new form beside the old so nothing breaks. Then migrate call sites in batches sized by blast radius (per package, per directory), each batch its own ticket blocked by the expand, with CI staying green batch to batch because the old form still exists. Finally contract: delete the old form once no caller remains, in a ticket blocked by every migrate batch. If even the batches cannot stay green alone, keep the sequence but let them share an integration branch, all blocking a final integrate-and-verify ticket where green is promised.

### 4. Quiz the user

Present the breakdown as a numbered list. Per ticket, show:

- **Title**: a short descriptive name
- **Blocked by**: which tickets must complete first, if any
- **What it delivers**: the end-to-end behaviour it makes work

Then ask:

- Is the granularity right — too coarse, or too fine?
- Are the blocking edges correct: does each ticket depend only on tickets that genuinely gate it?
- Should any tickets merge, or split further?

Iterate until the user approves.

### 5. Publish to the configured tracker

Publish the approved tickets. The tickets themselves are identical either way; only the shape of the blocking edges depends on what `/setup-matt-pocock-skills` configured:

- **Local files** → one file per ticket under `.scratch/<feature-slug>/issues/<NN>-<slug>.md`, numbered from `01` in dependency order (blockers first). Each file's "Blocked by" lists the numbers/titles it depends on. Use the per-ticket template below — one ticket per file, never a combined file.
- **A real tracker (GitHub, Linear, …)** → one issue per ticket, published in dependency order so blocking edges can reference real identifiers. Use the platform's native blocking relationship where one exists; otherwise record blockers in each ticket's "Blocked by". If the source was an existing issue, make each ticket its sub-issue (per the tracker doc's operation). Apply the `ready-for-agent` triage label unless instructed otherwise — the tickets are agent-grabbable by construction.

Work the **frontier**: any ticket whose blockers are all done. For a purely linear chain, that is top to bottom.

Never close or modify a parent issue.

<local-ticket-template>

# <NN>: <Ticket title>

**What to build:** the end-to-end behaviour this ticket makes work, from the user's perspective — not a layer-by-layer implementation list.

**Blocked by:** the numbers/titles of the gating tickets, or "None (can start immediately)".

**Status:** ready-for-agent

- [ ] Acceptance criterion 1
- [ ] Acceptance criterion 2

</local-ticket-template>

<issue-template>

## Parent (optional)

The parent issue's title, followed by its tracker reference.

## What to build

The end-to-end behaviour this ticket makes work, from the user's perspective, not layer-by-layer implementation.

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2

## Blocked by

- A reference to each blocking ticket, or "None (can start immediately)". Omit this section when blockers were set as native edges.

</issue-template>

In either form, avoid specific file paths and code snippets; they go stale fast. The exception: a prototype snippet that encodes a decision more precisely than prose (state machine, reducer, schema, type shape) may be inlined, noted as coming from a prototype, and trimmed to the decision-rich parts rather than a working demo.
