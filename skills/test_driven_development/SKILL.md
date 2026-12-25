---
name: test-driven-development
description: Use before writing implementation code for any feature or bugfix.
---

# Test-Driven Development (TDD)

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## The cycle in one line

Test first. Watch it fail. Then write the smallest code that makes it pass.

**Why the failure matters:** a test you never saw fail might not be testing the right thing at all.

Breaking the letter of these rules breaks their spirit.

## When to use it

**Always:**

- New features
- Bug fixes
- Refactoring
- Behaviour changes

**Possible exceptions — ask your human partner first:**

- Throwaway prototypes
- Generated code
- Configuration files

"Skip TDD just this once" is rationalisation. Stop there.

## The iron law

```
NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST
```

Wrote the code before the test? Delete it and start over.

**No exceptions:**

- Not kept as "reference"
- Not "adapted" while writing tests
- Not even looked at
- Delete means delete

Implement fresh, driven by the tests. Period.

## Red – green – refactor

```dot
digraph tdd_cycle {
    rankdir=LR;
    red [label="RED\nWrite failing test", shape=box, style=filled, fillcolor="#ffcccc"];
    verify_red [label="Verify fails\ncorrectly", shape=diamond];
    green [label="GREEN\nMinimal code", shape=box, style=filled, fillcolor="#ccffcc"];
    verify_green [label="Verify passes\nAll green", shape=diamond];
    refactor [label="REFACTOR\nClean up", shape=box, style=filled, fillcolor="#ccccff"];
    next [label="Next", shape=ellipse];

    red -> verify_red;
    verify_red -> green [label="yes"];
    verify_red -> red [label="wrong\nfailure"];
    green -> verify_green;
    verify_green -> refactor [label="yes"];
    verify_green -> green [label="no"];
    refactor -> verify_green [label="stay\ngreen"];
    verify_green -> next;
    next -> red;
}
```

### RED — write a failing test

One minimal test showing what should happen.

<Good>
```typescript
test('retries failed operations 3 times', async () => {
  let attempts = 0;
  const operation = () => {
    attempts++;
    if (attempts < 3) throw new Error('fail');
    return 'success';
  };

  const result = await retryOperation(operation);

  expect(result).toBe('success');
  expect(attempts).toBe(3);
});
```
Clear name, real behaviour, one thing.
</Good>

<Bad>
```typescript
test('retry works', async () => {
  const mock = jest.fn()
    .mockRejectedValueOnce(new Error())
    .mockRejectedValueOnce(new Error())
    .mockResolvedValueOnce('success');
  await retryOperation(mock);
  expect(mock).toHaveBeenCalledTimes(3);
});
```
Vague name; tests the mock, not the code.
</Bad>

**Requirements:** one behaviour, a clear name, real code (mocks only when unavoidable).

### Verify RED — watch it fail

**Mandatory. Never skip.**

```bash
npm test path/to/test.test.ts
```

Confirm the test fails (rather than errors), the failure message is the expected one, and it fails because the feature is missing — not because of a typo.

**It passes already?** You are testing existing behaviour; fix the test.
**It errors?** Fix the error and re-run until it fails correctly.

### GREEN — minimal code

The simplest code that passes:

<Good>
```typescript
async function retryOperation<T>(fn: () => Promise<T>): Promise<T> {
  for (let i = 0; i < 3; i++) {
    try {
      return await fn();
    } catch (e) {
      if (i === 2) throw e;
    }
  }
  throw new Error('unreachable');
}
```
Just enough to pass.
</Good>

<Bad>
```typescript
async function retryOperation<T>(
  fn: () => Promise<T>,
  options?: {
    maxRetries?: number;
    backoff?: 'linear' | 'exponential';
    onRetry?: (attempt: number) => void;
  }
): Promise<T> {
  // YAGNI
}
```
Over-engineered.
</Bad>

No extra features, no refactoring other code, no "improvements" beyond the test.

### Verify GREEN — watch it pass

**Mandatory.**

```bash
npm test path/to/test.test.ts
```

Confirm: the test passes, the other tests still pass, and the output is pristine (no errors or warnings).

**Your test fails?** Fix the code, not the test.
**Other tests fail?** Fix that now.

**"Other tests" means the project's whole suite, not your file.** A green run of the test you wrote is not a green suite. Before calling the change done, run the project's own test command — bare `pytest`, `npm test`, `cargo test`, whatever the repo uses — even if your task named a single test file. A task's scope statement bounds the deliverable, not your verification. Every failure that run shows, including ones you did not cause, gets named in your report; a red test you watched scroll past in silence makes the report false by omission.

### REFACTOR — clean up

Only after green: remove duplication, improve names, extract helpers. Tests stay green throughout, and no behaviour is added.

### Repeat

The next feature starts with its own failing test.

## What good tests look like

| Quality | Good | Bad |
|---------|------|-----|
| **Minimal** | One thing. An "and" in the name means split it. | `test('validates email and domain and whitespace')` |
| **Clear** | The name describes the behaviour | `test('test1')` |
| **Shows intent** | Demonstrates the desired API | Obscures what the code should do |

Before writing or changing a test, read [writing-good-tests.md](writing-good-tests.md) for the rules that keep tests honest:

- Name, in advance, the production change that would make the test fail
- Assert on real behaviour, never on mock behaviour
- Keep test-only code in test utilities, out of production classes
- Understand a dependency's side effects before mocking it

## Excuses that do not hold up

| Excuse | Reality |
|--------|---------|
| "Too simple to test" | Simple code breaks, and the test takes 30 seconds. |
| "I'll test after" | Tests written afterwards pass immediately, proving nothing. They may test the wrong thing, or the implementation instead of the behaviour, or miss the forgotten edge case. Never watching a failure means never proving the test can catch the bug; test-first forces that failure. |
| "Same goals, spirit not ritual" | Tests-after answer "what does this do?"; tests-first answer "what should this do?" Written after, they are biased by the code — you verify remembered cases, not discoverable ones. Coverage without proof. |
| "Already tested manually" | Manual testing leaves no record, cannot be re-run when code changes, and drops cases under pressure. "Worked when I tried it" is not comprehensive; automated tests run identically every time. |
| "Deleting X hours is wasteful" | Sunk cost: that time is spent either way. The real choice is rewriting with TDD (high confidence) versus keeping the code and bolting tests on (low confidence, likely bugs). Keeping untrusted code is the waste. |
| "Keep it as reference, tests first" | You will adapt it. That is testing after. Delete means delete. |
| "Need to explore first" | Fine — explore, throw it away, then start with TDD. |
| "Hard to test" | Listen to the test: hard to test means hard to use. |
| "TDD slows me down" | TDD is the pragmatic path — bugs caught before commit, regressions prevented, fearless refactoring. Shortcuts mean debugging in production, which is slower. |
| "Manual is faster" | Manual testing does not prove edge cases, and you re-test on every change. |
| "Existing code has no tests" | You are improving it; add tests for the existing code. |

## Red flags — stop and start over

- Code before test
- Test written after implementation
- Test passes immediately
- Cannot explain why the test failed
- Tests promised "later"
- "Just this once" rationalising
- "I already manually tested it"
- "Tests after achieve the same purpose"
- "Spirit, not ritual"
- "Keep as reference" / "adapt existing code"
- "Already spent X hours, deleting is wasteful"
- "TDD is dogmatic; I'm being pragmatic"
- "This is different because..."

**Every one of these means: delete the code, start over with TDD.**

## Worked example: a bug fix

**Bug:** empty email is accepted.

**RED**
```typescript
test('rejects empty email', async () => {
  const result = await submitForm({ email: '' });
  expect(result.error).toBe('Email required');
});
```

**Verify RED**
```bash
$ npm test
FAIL: expected 'Email required', got undefined
```

**GREEN**
```typescript
function submitForm(data: FormData) {
  if (!data.email?.trim()) {
    return { error: 'Email required' };
  }
  // ...
}
```

**Verify GREEN**
```bash
$ npm test
PASS
```

**REFACTOR** — extract validation for multiple fields if needed.

## Verification checklist

Before marking work complete:

- [ ] Every new function/method has a test
- [ ] Each test was watched failing before implementation
- [ ] Each failure had the expected reason (missing feature, not a typo)
- [ ] Code written was minimal for each test
- [ ] All tests pass
- [ ] Output pristine — no errors, no warnings
- [ ] Real code under test; mocks only where unavoidable
- [ ] Edge cases and errors covered

Cannot tick every box? TDD was skipped. Start over.

## When you are stuck

| Problem | Solution |
|---------|----------|
| Don't know how to test it | Write the API you wish existed. Write the assertion first. Ask your human partner. |
| Test too complicated | The design is too complicated; simplify the interface. |
| Everything must be mocked | The code is too coupled; use dependency injection. |
| Test setup is huge | Extract helpers. Still complex? Simplify the design. |

## Debugging

Found a bug? Write a failing test that reproduces it, then follow the cycle. The test proves the fix and guards against regression. Never fix a bug without a test.

## The final rule

```
Production code → a test exists and failed first
Otherwise → not TDD
```

No exceptions without your human partner's permission.
