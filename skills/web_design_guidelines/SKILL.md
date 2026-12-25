---
name: web-design-guidelines
description: Audit interface code against the Web Interface Guidelines. Reach for this when someone asks for a UI review, an accessibility check, a design or UX audit, or a comparison against current best practice.
metadata:
  author: vercel
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Auditing against the Web Interface Guidelines

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

This skill reviews source files and reports where they fall short of the Web Interface Guidelines.

## Where the rules live

The rule set changes over time, so never work from memory. At the start of every review, fetch the current version with WebFetch:

```
https://raw.githubusercontent.com/vercel-labs/web-interface-guidelines/main/command.md
```

That document carries both the rules themselves and the exact reporting format to follow.

## Running a review

1. Pull the latest guidelines from the address above.
2. Open the files the user named — a single file or a pattern matching several. If they named nothing, ask which files they want looked at before going further.
3. Walk the code rule by rule against the fetched guidelines; do not skip rules because they look unlikely to apply.
4. Report each finding compactly in the `file:line` style the guidelines prescribe, so the reader can jump straight to the offending spot.
