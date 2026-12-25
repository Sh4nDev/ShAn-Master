---
name: "gh-fix-ci"
description: "Use when asked to debug or fix failing GitHub PR checks running in GitHub Actions: inspect checks and logs with `gh`, summarize the failure, draft a fix plan, and implement only after explicit approval. External providers (Buildkite, for example) are out of scope — report just the details URL."
---

# Fixing Failing PR Checks

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## Overview

Use `gh` to locate the failing PR checks, pull GitHub Actions logs for the actionable failures, summarize the failure snippet, propose a fix plan, and implement only once the user explicitly approves. If a plan-oriented skill (such as `create-plan`) is available, use it; otherwise draft a concise plan inline and ask for approval before implementing.

**Prerequisite:** authenticate the GitHub CLI once (`gh auth login`), then confirm with `gh auth status` — repo and workflow scopes are typically required.

## Inputs

- `repo` — path inside the repo (default `.`)
- `pr` — PR number or URL (optional; defaults to the current branch's PR)
- `gh` authentication for the repo host

## Quick start

- `python "<path-to-skill>/scripts/inspect_pr_checks.py" --repo "." --pr "<number-or-url>"`
- Add `--json` for machine-friendly output to summarize from.

## Workflow

1. **Verify gh authentication.** Run `gh auth status` in the repo. Unauthenticated? Ask the user to run `gh auth login` (repo + workflow scopes) before proceeding.
2. **Resolve the PR.** Prefer the current branch's PR via `gh pr view --json number,url`; if the user supplied a number or URL, use that directly.
3. **Inspect the failing checks (GitHub Actions only).**
   - Preferred: the bundled script, which absorbs `gh` field drift and job-log fallbacks:
     - `python "<path-to-skill>/scripts/inspect_pr_checks.py" --repo "." --pr "<number-or-url>"`
     - `--json` for machine-friendly output.
   - Manual fallback:
     - `gh pr checks <pr> --json name,state,bucket,link,startedAt,completedAt,workflow` — if a field is rejected, rerun with the fields `gh` reports as available.
     - For each failing check, extract the run id from `detailsUrl`, then:
       - `gh run view <run_id> --json name,workflowName,conclusion,status,url,event,headBranch,headSha`
       - `gh run view <run_id> --log`
     - Run log still in progress? Fetch job logs directly: `gh api "/repos/<owner>/<repo>/actions/jobs/<job_id>/logs" > "<path>"`.
4. **Scope out non-Actions checks.** A `detailsUrl` that isn't a GitHub Actions run gets labeled external, with only its URL reported. Don't attempt Buildkite or other providers — keep the workflow lean.
5. **Summarize the failures.** Failing check name, run URL if any, and a concise log snippet. Call out missing logs explicitly.
6. **Create a plan.** Draft it with the `create-plan` skill and request approval.
7. **Implement after approval.** Apply the approved plan, summarize diffs and tests, and ask about opening a PR.
8. **Recheck status.** After changes, suggest re-running the relevant tests and `gh pr checks` to confirm.

## Bundled resources

### scripts/inspect_pr_checks.py

Fetches failing PR checks, pulls GitHub Actions logs, and extracts a failure snippet. Exits non-zero while failures remain, so automation can use it.

- `python "<path-to-skill>/scripts/inspect_pr_checks.py" --repo "." --pr "123"`
- `python "<path-to-skill>/scripts/inspect_pr_checks.py" --repo "." --pr "https://github.com/org/repo/pull/123" --json`
- `python "<path-to-skill>/scripts/inspect_pr_checks.py" --repo "." --max-lines 200 --context 40`
