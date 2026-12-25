---
name: writing-guidelines
description: Check docs and prose against the Writing Guidelines. Use when asked to "review my docs", "check writing style", "audit prose", "review docs voice and tone", or "check this page against the writing handbook".
metadata:
  author: vercel
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Reviewing Against the Writing Guidelines

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Audit files for compliance with the Writing Guidelines, working from the current published rules rather than memory.

## How a review runs

1. Fetch the latest guidelines from the source URL below.
2. Read the specified files — or ask the user which files or pattern to review.
3. Check the text against every rule in the fetched guidelines.
4. Report findings in the terse `file:line` format.

## Guidelines source

Fetch fresh rules before each review; do not rely on a cached copy:

```
https://raw.githubusercontent.com/vercel-labs/writing-guidelines/main/command.md
```

Retrieve it with WebFetch. The fetched content carries both the rules and the output-format instructions, so follow those for the report shape.

## Usage

Given a file or pattern argument: fetch the guidelines, read the matching files, apply all rules, and output findings in the format the guidelines specify. Given no files, ask the user which ones to review before starting.
