---
name: implement
description: "Build the work described in a spec or ticket set."
disable-model-invocation: true
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Take the spec or tickets the user points to and turn them into working code.

When a ticket reference is given, pull that ticket — plus its parent spec when one exists — from the tracker, and name its title out loud before you begin. If the reference could mean more than one thing, stop and clarify instead of guessing.

Where a sensible test seam was agreed in advance, build test-first using the `tdd` skill.

Check types often as you go, run the individual test files you are touching often, and save one complete test-suite run for the finish.

When the work is complete, commit it on the branch you are already on. Then run the `code-review` skill over every commit from this session, and land any resulting fixes as additional commits.
