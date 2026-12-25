---
name: claude-handoff
description: Pass the current conversation to a fresh background agent that takes over the work straight away.
argument-hint: "What will the next session be used for?"
disable-model-invocation: true
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Summarise the current conversation as a handoff a fresh agent can continue from. Save that summary in the user's OS temporary directory, then start a background agent seeded with it as its prompt: `claude --bg --name "<descriptive name>" -- "$(cat <summary file>)"`. Feeding the file in this way stops the shell from executing backticks or expanding `$` inside the summary. The new agent starts in the current working directory and returns immediately; the user manages it with `claude agents`.

Always pass `-n`/`--name` with a descriptive name (for example `--name "Fix login bug"`): it becomes the display name in the job list, the session picker, and the terminal title.

Give the summary a "suggested skills" section naming the skills the next agent should call the Skill tool for.

Content already captured in other artifacts — specs, plans, ADRs, issues, commits, diffs — is not duplicated; reference those by path or URL instead.

Sensitive information (API keys, passwords, personally identifiable information) is redacted, because the summary becomes the agent's prompt.

Arguments from the user describe what the next session will focus on; tailor the summary to that focus.
