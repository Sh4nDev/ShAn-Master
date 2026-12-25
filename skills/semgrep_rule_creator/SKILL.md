---
name: semgrep-rule-creator
description: Writing custom Semgrep rules that detect security vulnerabilities, bug patterns, and code patterns. Use it when authoring Semgrep rules or building custom static analysis detections.
allowed-tools: Bash Read Write Edit Glob Grep WebFetch
---

# Writing Semgrep Rules That Hold Up

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

The goal is a production-quality rule: properly tested, properly validated, and quiet on safe code.

## Use it for

- Rules aimed at a specific bug pattern
- Rules that detect security vulnerabilities in your codebase
- Taint-mode rules for data-flow vulnerabilities
- Rules that enforce coding standards

## Not for

- Running existing Semgrep rulesets
- General static analysis with no custom rules — that is the `static-analysis` skill

## Shortcuts to refuse

- **"The pattern looks complete"** — run `semgrep --test --config <rule-id>.yaml <rule-id>.<ext>` anyway. Untested rules hide false positives and false negatives.
- **"It matches the vulnerable case"** — that is half the job. Confirm the safe cases do not match; false positives are what break trust in a rule.
- **"Taint mode is overkill here"** — when data flows from user input to a dangerous sink, taint mode is more precise than pattern matching.
- **"One test is enough"** — cover edge cases: different coding styles, sanitised inputs, safe alternatives, boundary conditions.
- **"I'll optimise the patterns first"** — correctness first, optimisation after every test passes. Premature optimisation causes regressions.
- **"The AST dump is too complex"** — the AST shows exactly how Semgrep sees the code. Skipping it produces patterns that miss syntactic variations.

## Anti-patterns

**Too broad** — matches everything, detects nothing:

```yaml
# BAD: Matches any function call
pattern: $FUNC(...)

# GOOD: Specific dangerous function
pattern: eval(...)
```

**No safe cases in the tests** — false positives go undetected:

```python
# BAD: Only tests vulnerable case
# ruleid: my-rule
dangerous(user_input)

# GOOD: Include safe cases to verify no false positives
# ruleid: my-rule
dangerous(user_input)

# ok: my-rule
dangerous(sanitize(user_input))

# ok: my-rule
dangerous("hardcoded_safe_value")
```

**Too specific** — variations slip past:

```yaml
# BAD: Only matches exact format
pattern: os.system("rm " + $VAR)

# GOOD: Matches all os.system calls with taint tracking
mode: taint
pattern-sources:
  - pattern: input(...)
pattern-sinks:
  - pattern: os.system(...)
```

## How strict this workflow is

Strict. Do not skip steps:

- **Documentation first** — read the [Documentation](#documentation) links before writing rules.
- **Tests come before the rule**, always.
- **Every test passes** — "most tests pass" is not acceptable.
- **Optimisation last** — simplify patterns only once all tests are green.
- **No generic patterns** — rules are specific, never broad.
- **Taint mode preferred** for data-flow vulnerabilities.
- **One YAML file, one rule** — never combine several rules in a single file.
- **No generic-language rules** — when targeting a specific language, avoid `languages: generic`.
- **No `todook` or `todoruleid` annotations** — parking future improvements in test files with `todoruleid: <rule-id>` or `todook: <rule-id>` is forbidden.

## The shape of the work

Rules are built iteratively: analyse the problem, write the tests, study the AST, write the rule, iterate until every test passes, then optimise.

Choosing an approach:

- **Taint mode (preferred)** — data-flow problems, where untrusted input reaches a dangerous sink.
- **Pattern matching** — simple syntactic patterns with no data-flow requirement.

Taint earns its preference because pattern matching sees syntax without context. A pattern `eval($X)` matches both `eval(user_input)`, which is vulnerable, and `eval("safe_literal")`, which is not. Taint mode tracks the data flow and alerts only when untrusted data actually reaches the sink, which cuts false positives dramatically for injection vulnerabilities.

Switching approaches mid-stream is fine. If taint is not propagating as expected, or produces too many false positives or negatives, move to pattern matching; if pattern matching flags the safe cases, try taint instead. A working rule is the goal, not rigid adherence to one approach.

**Output structure** — exactly two files, in a directory named after the rule-id:

```
<rule-id>/
├── <rule-id>.yaml     # Semgrep rule
└── <rule-id>.<ext>    # Test file with ruleid/ok annotations
```

## A minimal working example

```yaml
rules:
  - id: insecure-eval
    languages: [python]
    severity: HIGH
    message: User input passed to eval() allows code execution
    mode: taint
    pattern-sources:
      - pattern: request.args.get(...)
    pattern-sinks:
      - pattern: eval(...)
```

Its test file, `insecure-eval.py`:

```python
# ruleid: insecure-eval
eval(request.args.get('code'))

# ok: insecure-eval
eval("print('safe')")
```

Run the tests from the rule directory: `semgrep --test --config <rule-id>.yaml <rule-id>.<ext>`

## Where the detail lives

- Commands, pattern operators, and taint-mode syntax: [quick-reference.md]({baseDir}/references/quick-reference.md)
- The full workflow with examples — required reading: [workflow.md]({baseDir}/references/workflow.md)

## Workflow checklist

Copy this and track progress against it:

```
Semgrep Rule Progress:
- [ ] Step 1: Analyze the Problem
- [ ] Step 2: Write Tests First
- [ ] Step 3: Analyze AST structure
- [ ] Step 4: Write the rule
- [ ] Step 5: Iterate until all tests pass (semgrep --test)
- [ ] Step 6: Optimize the rule (remove redundancies, re-test)
- [ ] Step 7: Final Run
```

## Documentation

**Required:** before writing any rule, use WebFetch to read **all seven** of these:

1. [Rule Syntax](https://raw.githubusercontent.com/semgrep/semgrep-docs/refs/heads/main/docs/writing-rules/rule-syntax.mdx)
2. [Pattern Syntax](https://raw.githubusercontent.com/semgrep/semgrep-docs/refs/heads/main/docs/writing-rules/pattern-syntax.mdx)
3. [Testing Rules](https://raw.githubusercontent.com/semgrep/semgrep-docs/refs/heads/main/docs/writing-rules/testing-rules.mdx)
4. [Taint analysis](https://raw.githubusercontent.com/semgrep/semgrep-docs/refs/heads/main/docs/writing-rules/data-flow/taint-mode/overview.mdx)
5. [Advanced techniques for taint analysis](https://raw.githubusercontent.com/semgrep/semgrep-docs/refs/heads/main/docs/writing-rules/data-flow/taint-mode/advanced.mdx)
6. [Constant propagation](https://raw.githubusercontent.com/semgrep/semgrep-docs/refs/heads/main/docs/writing-rules/data-flow/constant-propagation.mdx)
7. [Trail of Bits Testing Handbook - Semgrep chapter](https://raw.githubusercontent.com/trailofbits/testing-handbook/refs/heads/main/content/docs/static-analysis/semgrep/10-advanced.md)
