---
name: handoff
description: Distil the current conversation into a handoff document another agent can pick up.
argument-hint: "What will the next session be used for?"
disable-model-invocation: true
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Produce a handoff document summarising the current conversation so a fresh agent can continue the work. It is saved in the user's OS temporary directory (`$TMPDIR`, else `/tmp`; `%TEMP%` on Windows) — not in the current workspace.

Open the document with the date and time it was written, and warn the next agent that every claim was true at that moment but may have moved on: any state it relies on (branches, PRs, issues) gets checked before being acted on.

Give the document a "suggested skills" section naming the skills the next agent should call the Skill tool for.

Content already captured in other artifacts — specs, plans, ADRs, issues, commits, diffs — is referenced by path or URL, never duplicated.

Sensitive information such as API keys, passwords, or personally identifiable information is redacted.

Arguments from the user describe the next session's focus; tailor the document to it.
