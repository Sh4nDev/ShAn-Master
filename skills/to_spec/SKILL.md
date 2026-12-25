---
name: to-spec
description: "Synthesise the current conversation into a spec and publish it to the project issue tracker — no interview, only what has already been discussed."
disable-model-invocation: true
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

This skill turns the current conversation and your understanding of the codebase into a spec. Do not interview the user; synthesise what you already know.

The issue tracker and triage label vocabulary should already have been provided. If they have not, tell the user to run `/setup-matt-pocock-skills`.

## Process

1. Explore the repo to understand the codebase's current state, if you have not already. Use the project's domain glossary vocabulary throughout the spec, and respect any ADRs in the area you are touching.

2. Sketch the seams at which the feature will be tested. Prefer existing seams over new ones, and the highest seam possible; if new seams are unavoidable, propose them as high as you can. Fewer seams is better — ideally one. Check with the user that these seams match their expectations.

3. Write the spec from the template below and publish it to the project issue tracker with the `ready-for-agent` triage label applied; no further triage is needed.

<spec-template>

## Problem Statement

The problem the user faces, from the user's perspective.

## Solution

The solution, from the user's perspective.

## User Stories

A LONG, numbered list, each in the form:

1. As an <actor>, I want a <feature>, so that <benefit>

<user-story-example>
1. As a mobile bank customer, I want to see balance on my accounts, so that I can make better informed decisions about my spending
</user-story-example>

Make the list extremely extensive, covering every aspect of the feature.

## Implementation Decisions

The decisions that were made, which may include:

- Modules to be built or modified
- Interfaces of those modules that will change
- Technical clarifications from the developer
- Architectural decisions
- Schema changes
- API contracts
- Specific interactions

Leave out specific file paths and code snippets — they go stale quickly. One exception: where a prototype produced a snippet encoding a decision more precisely than prose can (a state machine, reducer, schema, type shape), inline it within the relevant decision, note briefly that it came from a prototype, and trim it to the decision-rich parts rather than a working demo.

## Testing Decisions

The testing decisions that were made, including:

- What makes a good test here (external behaviour only, not implementation details)
- Which modules will be tested
- Prior art — similar tests already in the codebase

## Out of Scope

What this spec deliberately does not cover.

## Further Notes

Anything else worth recording about the feature.

</spec-template>
