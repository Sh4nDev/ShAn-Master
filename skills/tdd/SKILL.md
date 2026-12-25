---
name: tdd
description: Test-driven development — use when the user wants features built or bugs fixed test-first, mentions "red-green-refactor", or asks for integration tests.
---

# Test-Driven Development

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

At its heart TDD is a loop: red, then green, then repeat. This skill is the reference that keeps that loop producing tests worth keeping — what makes a test good, where tests belong, the traps to avoid, and the loop's rules. Every section applies on every cycle, so consult them before and during the work, not afterwards.

While exploring the codebase, read `GLOSSARY.md` if one exists, so test names and interface vocabulary speak the project's domain language, and respect any ADRs covering the area you are touching.

## What makes a test good

A good test checks behaviour through a public interface and knows nothing about implementation details. The code underneath can be rewritten wholesale; the test should not care. It reads like a specification — "user can checkout with valid cart" states exactly which capability exists — and it survives refactors precisely because internal structure is none of its business.

Examples live in [tests.md](tests.md); mocking guidance in [mocking.md](mocking.md).

## Seams: deciding where tests attach

A **seam** is the public boundary where behaviour can be observed without reaching inside. Tests attach at seams, never to internals.

**Only test at seams agreed in advance.** Before writing any test, list the seams you intend to cover and confirm them with the user; no test gets written at an unconfirmed seam. Everything cannot be tested, so agreeing seams up front is how effort lands on critical paths and complex logic rather than every edge case.

Ask: "What's the public interface, and which seams should we test?" For each proposed seam, add a one-line note on what it catches and what it misses.

When the interface's shape is itself the open question — how deep the module should be, where the seam belongs, what the interface should expose — load the `codebase-design` skill for the vocabulary. It is the shared source for module, interface, depth, seam, adapter, leverage, and locality, and it is a reference to consult, not a session to run.

## Anti-patterns

- **Coupled to implementation:** mocking internal collaborators, testing private methods, or verifying through a side channel (querying the database instead of using the interface). The tell-tale sign: a refactor that changes no behaviour breaks the test.
- **Tautological:** the assertion recomputes the expected value the same way the code does — `expect(add(a, b)).toBe(a + b)`, a hand-derived snapshot, a constant asserted equal to itself — so it passes by construction and can never disagree. Expected values must come from an independent source of truth: a known-good literal, a worked example, the spec.
- **Mock drift:** a boundary mock returns, raises, or writes something the real dependency never would, so the test passes against behaviour that does not exist. Mock behaviour also needs an independent source: a recorded response, the dependency's docs or types, a contract test.
- **Horizontal slicing:** all the tests first, then all the implementation. Bulk-written tests verify _imagined_ behaviour — the shape of things rather than user-facing behaviour — go insensitive to real changes, and lock in test structure before the implementation is understood. Work in **vertical slices** instead: one test, one implementation, repeat, each test a **tracer bullet** informed by what the previous cycle taught you.

## Rules of the loop

- **Red before green.** The failing test comes first; then write only enough code to pass it. Do not anticipate future tests or add speculative features.
- **One slice per cycle.** One seam, one test, one minimal implementation.
- **Refactoring sits outside the loop.** It belongs to the review stage (see the `code-review` skill), not to the red → green cycle.
