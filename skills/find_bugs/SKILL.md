---
name: find-bugs
description: Hunt bugs, security vulnerabilities, and code-quality problems in the current branch's changes. Use when asked to review changes, find bugs, do a security review, or audit branch code.
---

# Find Bugs

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Review this branch's changes for bugs, security vulnerabilities, and code-quality issues, in five phases. Report only — make no changes; the user decides what gets addressed.

## Phase 1: Gather the complete input

1. Pull the FULL diff: `git diff $(gh repo view --json defaultBranchRef --jq '.defaultBranchRef.name')...HEAD`
2. If the output truncates, read each changed file individually until every changed line has been seen.
3. List all files modified in the branch before going further.

## Phase 2: Map the attack surface

For each changed file, identify and list:

- every user input (request params, headers, body, URL components)
- every database query
- every authentication/authorization check
- every session/state operation
- every external call
- every cryptographic operation

## Phase 3: Run the security checklist

Every item, for every file:

- [ ] **Injection** — SQL, command, template, header
- [ ] **XSS** — are all template outputs properly escaped?
- [ ] **Authentication** — auth checks on all protected operations?
- [ ] **Authorization/IDOR** — access control verified, not merely authentication?
- [ ] **CSRF** — state-changing operations protected?
- [ ] **Race conditions** — TOCTOU in any read-then-write pattern?
- [ ] **Session** — fixation, expiration, secure flags?
- [ ] **Cryptography** — secure randomness, proper algorithms, no secrets in logs?
- [ ] **Information disclosure** — error messages, logs, timing attacks?
- [ ] **DoS** — unbounded operations, missing rate limits, resource exhaustion?
- [ ] **Business logic** — edge cases, state-machine violations, numeric overflow?

## Phase 4: Verify each candidate issue

Before reporting anything, check whether it's already handled elsewhere in the changed code, search for existing tests covering the scenario, and read the surrounding context to confirm the issue is real.

## Phase 5: Audit yourself before concluding

Mandatory before finalizing:

1. List every file reviewed and confirm each was read completely.
2. List every checklist item, noting whether issues were found or it's confirmed clean.
3. List any areas that could NOT be fully verified, and why.
4. Only then present the final findings.

## Output format

Priority order: security vulnerabilities, then bugs, then code quality. Skip stylistic and formatting nits.

Each issue gets:

- **File:Line** — brief description
- **Severity** — Critical / High / Medium / Low
- **Problem** — what's wrong
- **Evidence** — why it's real (not already fixed, no existing test, …)
- **Fix** — a concrete suggestion
- **References** — OWASP, RFCs, or other standards where applicable

Nothing significant found? Say so plainly — never invent issues to fill the report.
