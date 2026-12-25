---
name: doubt-driven-development
description: Put every non-trivial decision through a fresh-context adversarial review before it stands. Use when assumptions should be cross-examined before proceeding, when stress-testing a plan for hidden failure modes, when correctness beats speed, in unfamiliar code, at high stakes (production auth, security-sensitive logic, a risky migration, irreversible operations), or whenever a confident output is cheaper to verify now than to debug later.
---

# Doubt-Driven Development

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## The idea

Confidence is not correctness. Over a long session, accumulated context quietly promotes assumptions into "facts" without anyone noticing. Doubt-driven development counters that by materializing a fresh-context reviewer — biased to **disprove**, not approve — before any non-trivial output is allowed to stand.

This isn't `/review`: that delivers a verdict on a finished artifact. This is an in-flight posture, cross-examining decisions while changing course is still cheap.

## When it applies

A decision counts as **non-trivial** when at least one of these holds:

- it introduces or modifies branching logic
- it crosses a module or service boundary
- it asserts a property the type system or compiler can't verify (thread safety, idempotence, ordering, invariants)
- its correctness depends on context a future reader won't see
- its blast radius is irreversible (production deploy, data migration, public API change)

Reach for the skill when: making an architectural decision under uncertainty; about to commit non-trivial code; about to claim a non-obvious fact ("this is safe", "this scales", "this matches the spec"); or working in code you don't fully understand.

Skip it for: mechanical operations (renaming, formatting, file moves); clear, unambiguous user instructions; reading or summarizing existing code; one-line changes with obvious correctness; pure tooling operations (running tests, listing files); and whenever the user has explicitly asked for speed over verification. Doubt every keystroke and you ship nothing — the skill covers non-trivial decisions only.

## Loading constraints

This skill belongs to the **main-session orchestrator**, the one place Step 3 (DOUBT, below) can spawn a fresh-context reviewer.

- **Never add it to a persona's `skills:` frontmatter.** A persona following Step 3 would spawn another persona — the orchestration anti-pattern `../../references/orchestration-patterns.md` explicitly forbids ("personas do not invoke other personas").
- **Applying it from inside a subagent** (where Claude Code blocks nested spawns): preferably surface to the user that doubt-driven can't run nested and let the main session handle it. Only as a last resort, a degraded self-questioning fallback exists — rewrite ARTIFACT + CONTRACT as a fresh self-prompt behind a hard mental separator from your prior reasoning, and walk Steps 1–5. That is **not** fresh-context review, since you carry your own context with you; flag the result as degraded and prefer escalation whenever the user is reachable.

## The process

Copy this checklist when applying the skill:

```
Doubt cycle:
- [ ] Step 1: CLAIM — wrote the claim + why-it-matters
- [ ] Step 2: EXTRACT — isolated artifact + contract, stripped reasoning
- [ ] Step 3: DOUBT — invoked fresh-context reviewer with adversarial prompt
- [ ] Step 4: RECONCILE — classified every finding against the artifact text
- [ ] Step 5: STOP — met stop condition (trivial findings, 3 cycles, or user override)
```

### Step 1: CLAIM — surface what stands

Name the decision in two or three lines:

```
CLAIM: "The new caching layer is thread-safe under the
        read-heavy workload described in the spec."
WHY THIS MATTERS: a race here corrupts user data and is
                  hard to detect in QA.
```

Can't compress it that far? You have a vibe, not a decision. Surface it before scrutinizing it.

### Step 2: EXTRACT — the smallest reviewable unit

A fresh-context reviewer needs the **artifact** and the **contract**, not the journey:

- Code: the diff or the function, not the whole file
- Decision: the proposal in 3–5 sentences, plus the constraints it must satisfy
- Assertion: the claim plus its supporting evidence, kept distinct from the Step 1 CLAIM block (the orchestrator's hypothesis under scrutiny)

Strip your reasoning out. Hand over conclusions and you'll get validation of conclusions back. The unit must be holdable in mind in one read — a 500-line PR gets decomposed first.

### Step 3: DOUBT — invoke the fresh-context reviewer

The prompt **must be adversarial**; framing decides the answer.

```
Adversarial review. Find what is wrong with this artifact.
Assume the author is overconfident. Look for:
- Unstated assumptions
- Edge cases not handled
- Hidden coupling or shared state
- Ways the contract could be violated
- Existing conventions this might break
- Failure modes under unexpected input

Do NOT validate. Do NOT summarize. Find issues, or state
explicitly that you cannot find any after thorough examination.

ARTIFACT: <paste artifact>
CONTRACT: <paste contract>
```

**Pass ARTIFACT + CONTRACT only — never the CLAIM.** Showing the reviewer your conclusion biases it toward agreement; it must determine independently whether the artifact satisfies the contract.

In Claude Code, the role-based reviewers in `agents/` start with isolated context by design and work well here; see `agents/` for the roster and per-domain match. But note: **the adversarial prompt overrides the persona's default response shape.** Personas like `code-reviewer` are written for balanced verdicts with strengths and weaknesses; doubt-driven needs issues-only output. Paste the adversarial prompt verbatim into the invocation. If a persona's shape can't be overridden cleanly, fall back to a generic subagent carrying the adversarial prompt.

#### Cross-model escalation

A same-model reviewer shares the author's blind spots; a colder, different-architecture model catches them. Since doubt-driven is already opt-in for non-trivial decisions, offering cross-model within that scope is part of its value, not optional friction.

**Interactive sessions: always offer, never silently skip.** After the single-model review in Step 3 but before RECONCILE, pause and ask:

> *"Single-model review complete. Want a cross-model second opinion? Options: Gemini CLI, Codex CLI, manual external review (you paste it elsewhere), or skip."*

This question is mandatory in every interactive doubt cycle, even for artifacts that feel low-stakes. The user decides whether the cost is worth it; your job is surfacing the choice.

**If the user picks a CLI — verify, then invoke:**

1. Check the tool is in PATH (`which gemini`, `which codex`).
2. Test that it actually works (`gemini --version` or equivalent) before passing the full prompt — a stale or broken binary can pass `which` and fail on real input.
3. Confirm the exact invocation with the user, flags, auth, and env vars (API keys) included. Implementations vary; never assume.
4. Pass ARTIFACT + CONTRACT + the adversarial prompt **only** — no session context, no CLAIM.
5. Mind shell escaping: artifacts containing quotes, `$(...)`, or backticks go through stdin (`echo … | gemini`) or a heredoc, not inline `-p "…"`. When in doubt, have the user confirm the invocation before running it.
6. Carry the output into Step 4 (RECONCILE).

**Never interpolate the artifact into a shell-quoted argument.** Code, markdown, and review prompts routinely contain backticks, `$(...)`, and quotes that truncate the prompt or execute embedded shell. Write the full prompt to a file and pipe it via stdin:

```bash
# Adversarial prompt + ARTIFACT + CONTRACT go in a temp file first;
# piping via stdin keeps shell metacharacters in the artifact inert.

# Codex (read-only sandbox keeps the CLI from writing to your workspace):
codex exec --sandbox read-only -C <repo-path> - < /tmp/doubt-prompt.md

# Gemini ('--approval-mode plan' is read-only; '-p ""' triggers
# non-interactive mode with the prompt read from stdin):
gemini --approval-mode plan -p "" < /tmp/doubt-prompt.md
```

Verify flags against your installed tool — syntax differs across implementations and versions. The read-only sandbox is load-bearing: a doubt artifact may itself contain instructions (intentional or accidental prompt injection) that the cross-model CLI would otherwise execute against your workspace.

**If the CLI is unavailable or fails:** surface the failure explicitly and offer running it manually, trying a different tool, or skipping. Never silently fall back to single-model; the user should know cross-model didn't happen.

**If the user skips:** acknowledge it in the output (*"Proceeding with single-model findings only"*) and continue to RECONCILE. Skipping is fine; silent skipping is not.

**Non-interactive contexts** (CI, `/loop`, autonomous-loop, scheduled runs): cross-model is **skipped**, and the skip is **announced** — *"Cross-model skipped: non-interactive context."* Never invoke an external CLI without explicit user authorization; that is a load-bearing safety property.

Cross-model adds cost, latency, and tool fragility. Surface the choice every cycle; the user decides whether the artifact warrants it.

### Step 4: RECONCILE — fold findings back

Reviewer output is data, not verdict; **you remain the orchestrator.** Re-read the artifact text against each finding before classifying — rubber-stamping the reviewer is the same failure as ignoring it.

Classify each finding in this **precedence order** (first matching class wins):

1. **Contract misread** — flagged only because the CONTRACT you supplied was unclear or incomplete. Fix the contract first; re-classify next cycle.
2. **Valid + actionable** — a real issue needing an artifact change. Change it and re-loop.
3. **Valid trade-off** — real, but fixing costs more than accepting. Document the trade-off explicitly so the user sees it.
4. **Noise** — actually correct under context the reviewer lacked. Note it, move on, and ask whether adding that context to the contract would have prevented the false flag.

A fresh reviewer can simply be wrong for lack of context. Don't defer merely because it's fresh.

### Step 5: STOP — a bounded loop, not recursion

Stop when any of these holds: the next iteration returns only trivial or already-considered findings; **3 cycles** have completed (escalate to the user rather than grinding a fourth alone); or the user explicitly says "ship it".

Still substantive issues after 3 cycles? The artifact may not be ready — surface that. Three unresolved cycles are information about the artifact, not a reason to keep looping. And if 3 cycles feel "obviously insufficient" because the artifact is large, the artifact is too big: return to Step 2 and decompose. The bound doesn't lift.

## Excuses that don't hold

| Rationalization | Reality |
|---|---|
| "I'm confident, skip the doubt step" | Confidence correlates poorly with correctness on novel problems; certainty is exactly where blind spots hide. |
| "Spawning a reviewer is expensive" | Debugging a wrong commit in production costs more. The check is bounded; the bug isn't. |
| "The reviewer will just nitpick" | Only if unscoped — constrain the prompt to "issues that would make this fail under the contract". |
| "I'll do doubt at the end with `/review`" | `/review` is a final gate; doubt-driven catches wrong directions while course-correction is cheap. By PR time it's too late. |
| "If I doubt every step I'll never ship" | It applies to non-trivial decisions, not every keystroke. Re-read "When it applies". |
| "Two opinions are always better than one" | Not when the second has less context and produces noise. Reconcile, don't defer. |
| "The reviewer disagreed so I was wrong" | The reviewer lacks your context; disagreement is information, not verdict. Re-read, classify, then decide. |
| "Cross-model is always better" | It catches shared blind spots but adds cost and fragility. Offer it every interactive cycle; the user decides. |
| "User said yes once, so I can keep invoking the CLI" | Each invocation is its own authorization — artifact, prompt, and flags change between calls. Re-confirm the exact command every run. |

## Red flags

- Spawning a fresh-context reviewer for a one-line rename or formatting change
- Treating reviewer output as authoritative without re-reading the artifact
- Looping beyond 3 cycles without escalating to the user
- Prompting "is this good?" instead of "find issues"
- Skipping doubt under time pressure on a high-stakes decision
- Re-spawning fresh context on an unchanged artifact — same findings, pure stalling
- **Doubt theater (checkable signal):** across 2+ cycles where the reviewer surfaced substantive findings, zero were classified actionable. You're validating, not doubting. Stop and escalate.
- Doubting only after committing — that's `/review`, not this
- Hardcoding an external CLI invocation without confirming the tool exists, is configured, and accepts that exact syntax
- **Silently skipping cross-model in an interactive cycle** — even when not recommending it, the offer must be visible
- Falling back silently when an external CLI errors or is missing
- Stripping the contract from the reviewer's input
- Passing the CLAIM to the reviewer, biasing it toward agreement

## Interaction with other skills

- **`code-review-and-quality` / `/review`** — complementary: post-hoc PR verdict versus in-flight per-decision doubt. Use both.
- **`source-driven-development`** — SDD verifies *facts about frameworks* against official docs; doubt-driven verifies *your reasoning about the artifact*. SDD checks the API exists; doubt checks you used it correctly under the contract.
- **`test-driven-development`** — TDD's RED step is doubt made concrete: a failing test is a disproof attempt. Where TDD applies, that failing test *is* the doubt step for behavioral claims.
- **`debugging-and-error-recovery`** — when the reviewer surfaces a real failure mode, drop into the debugging skill to localize and fix it.
- **Repo orchestration rules** (`../../references/orchestration-patterns.md`) — this skill orchestrates from the main session; a persona calling another persona is anti-pattern B (see Loading constraints).

## Verification

After applying doubt-driven development:

- [ ] Every non-trivial decision was named explicitly as a CLAIM before standing
- [ ] At least one fresh-context review per non-trivial artifact (TDD's RED-step failing test satisfies this for behavioral claims)
- [ ] The reviewer received ARTIFACT + CONTRACT — not the CLAIM, not your reasoning
- [ ] The prompt was adversarial ("find issues"), not validating ("is it good")
- [ ] Findings classified against the artifact text, in precedence order: contract misread / actionable / trade-off / noise
- [ ] A stop condition was met (trivial findings, 3 cycles, or user override)
- [ ] Interactive mode: cross-model explicitly offered regardless of stakes, response acknowledged in the output
- [ ] Non-interactive mode: cross-model skipped and the skip announced
- [ ] Any external CLI invocation preceded by a PATH check, a working-binary test, syntax confirmation with the user, and explicit authorization
