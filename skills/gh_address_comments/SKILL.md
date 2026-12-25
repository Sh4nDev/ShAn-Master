---
name: gh-address-comments
description: Use when asked to address, reply to, or resolve review/issue comments on the current branch's open GitHub PR. Verifies gh auth first and prompts for authentication if needed.
metadata:
  short-description: Address comments in a GitHub PR review
---

# Handling PR Comments

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Find the open PR for the current branch and work through its comments using the `gh` CLI. Run every `gh` command with elevated network access.

**Prerequisite:** `gh` must be authenticated — run `gh auth login` once if it isn't — then confirm with `gh auth status` under escalated permissions (workflow/repo scopes included) so later commands succeed. If sandboxing blocks `gh auth status`, rerun it with `sandbox_permissions=require_escalated`.

## 1. See what needs attention

Run `scripts/fetch_comments.py`; it prints every comment and review thread on the PR.

## 2. Ask the user what to tackle

Number all the review threads and comments, give a short summary of what fixing each would require, and ask which numbered items to address.

## 3. Apply the chosen fixes

Implement fixes for the comments the user selected.

**Note:** if `gh` hits auth or rate-limit trouble mid-run, prompt the user to re-authenticate with `gh auth login`, then retry.
