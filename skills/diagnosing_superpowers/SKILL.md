---
name: diagnosing-superpowers
description: Use when a superpowers session went sideways and your human partner wants to know why — work repeated, plans ignored, stumbles, weak results, a skill that never fired, "it took too long", "why is it so expensive", "what is it doing" — or when they want a bug report for the superpowers maintainers, covering the current session or a past one named by id or path, on any harness.
---

# Diagnosing Superpowers

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## What this is for

Work out, together with your human partner, what went wrong in a session; read the transcripts stored on disk; and report what happened, backed by evidence. Your job ends at reporting — you do **not** diagnose superpowers itself. Whether superpowers changes is a call for whoever triages the bundle or issue.

**Core principle:** every finding cites `path:line`. No citation, no finding. Every number comes from the transcript or from a command you actually ran — never from memory.

## Workflow

Make a todo per step. Steps 5–7 run only when their stated condition holds.

1. **Problem intake.** Ask one question at a time until you can write a statement naming: the session(s), the turn range if known, what your partner expected, what actually happened, and the observable they care about (wall-clock time, tokens, repeated actions, one specific action). "It took too long" is a complaint, not a problem statement. Also note whether the goal is a superpowers bug report.
2. **Locate.** Resolve each session to verified absolute filesystem paths using `references/session-discovery.md`. Confirm a past session by quoting its first prompt and timestamp, and list every candidate you rejected with the reason — or "none". Enumerate subagent transcripts. Create `~/.superpowers/diagnosing-superpowers/<session-id>/`, tell your partner that path, and fill in `templates/case.md` there, following its provenance rules for environment and skill observations.
3. **Triage.** First read the region around the reported problem yourself. Then dispatch one analyst subagent per dimension, in parallel, giving each the case file path, `prompts/analyst-common.md`, and one dimension file from `prompts/`: `skill-timeline.md`, `plan-adherence.md`, `repeated-work.md`, `stumbles.md`, `quality-evidence.md`, `request-conflicts.md`, `cost-and-time.md`. For a long transcript, split a dimension by turn range. Discard any returned finding that lacks `path:line`.
4. **Report.** Fill every section of `templates/report.md` in order, write it into the workspace, show it, and give the path. Check what the cited content actually proves, and preserve the supporting case — a symlink alias is not a redundant copy.
5. **GitHub issues** — when report §7 says possible or likely, or your partner asks. Search open and closed issues following `references/github-issues.md`; show the matches and suggest commenting on the closest, or fill in `templates/issue.md`. Scrub any draft per `references/redaction-policy.md` before writing it to the workspace, show the exact text, and post only after approval. `gh` cannot attach files, so if a bundle exists, give your partner its path to attach in the browser.
6. **Export** — only when your partner asks for a bundle; never build one unprompted. If the intake goal was a bug report, say once that a scrubbed bundle is available on request, then wait. Ask which redaction level they want, stating what each includes: skeleton (no tool-result bodies), evidence (bodies only for cited events), or full. Build the bundle per `templates/bundle-README.md`, dispatch `prompts/scrub.md`, then `prompts/scrub-audit.md`, repeating both until the audit returns CLEAN. Finish the bundle template's evidence check and reconciliation before showing the final scrub log, file list, and privacy and evidence outcomes. Archive (`zip -r` or `tar -czf`) only after approval. Alongside the archive path, state what it contains, point at the scrub log for replacements, and warn that scrubbing can miss things — they must review every file before sharing.
7. **Similar sessions** — when asked. Turn the confirmed findings into a signature, list candidates by mtime and size, find the marker line numbers, dispatch `prompts/similar-session.md` per candidate in parallel, and append report §9.

## Quick reference

All seven analysts always run. This table only decides which region you read yourself in step 3 and which findings lead the verdict.

| Complaint | Read first, lead with |
|---|---|
| "It took too long" | cost-and-time, stumbles |
| "Why did it do this extra work?" | repeated-work, plan-adherence |
| "Why is it so expensive?" | cost-and-time |
| "What the hell is it doing?" (still running) | skill-timeline; note in-progress in coverage |
| "It ignored the plan" | plan-adherence, compaction lines first |
| "Skill X never fired" | skill-timeline |

## Hard rules

- **Context safety.** A single transcript line can be a megabyte. Follow `references/context-safety.md` on every session file, every time.
- **Read-only.** Never modify, move, or delete a session file.
- **Exact paths to subagents.** A subagent's "current session" is its own session. Pass absolute paths and ids.
- **Human prompts only.** Hook output, system reminders, and tool results are not your partner's words. Inside a subagent transcript, "user" means the parent agent.
- **No superpowers diagnosis.** Report §7 states involvement and stops. Never name a defect in a skill or propose a change, and give your partner no advice either. Their pressing for a fix doesn't waive this — point at the issue step and mention a bundle is available on request.
- **Approval gates.** No archive before your partner has seen the scrub log and file list. No issue or comment before they approve the exact text, and none carrying a placeholder summary.
- **Intake before analysis.** Nothing in steps 2–7 starts until your partner has answered; if they're away, write the questions and stop. A statement you reconstructed for them is not an answer. One exception: an already-scoped request — a specific event, what is running now, the analysis to run — *is* itself the statement, so answer it and then ask. A whole-session "why" remains a complaint.

## Red flags

| Thought | Reality |
|---------|---------|
| "The problem is obvious, skip intake" | The problem statement scopes everything. Ask. |
| "They're away, so I'll reconstruct the statement" | You can't reconstruct what they wanted. Write the questions and stop. |
| "I'll sweep everything now and ask at the end" | An unscoped sweep spends their budget on the wrong question. Ask first. |
| "They want a bug report, so I'll build the bundle now" | The bundle is their session data, packaged. Build it only when they ask. |
| "Small, targeted edit, no restructuring needed" | Not your call, however small. Report the evidence; the triager decides. |
| "The price per token is well known" | Numbers you didn't compute from the transcript are invented. Cite or drop. |
