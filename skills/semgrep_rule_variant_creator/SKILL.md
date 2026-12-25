---
name: semgrep-rule-variant-creator
description: Porting an existing Semgrep rule to other languages. Use it when a rule needs variants in specified target languages; given a finished rule and the target languages, it produces an independent rule-plus-test directory for each language.
allowed-tools: Bash Read Write Edit Glob Grep WebFetch Workflow
---

# Porting a Semgrep Rule to Other Languages

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Each target language gets its own independent, test-driven porting cycle.

For a brand-new rule rather than a port, use `semgrep-rule-creator`: it starts from a bug-pattern description where this skill starts from a finished rule. That skill is also the reference for the fundamentals — taint mode versus pattern matching, why tests come first, how to narrow a rule once it passes. Porting applies those same judgements in a new language, so start there when the rule's structure is itself the open question.

## Run it as a workflow

Porting repeats the same four phases per language, so the orchestration ships as a dynamic workflow rather than instructions to re-follow each run:

```
/semgrep-rule-variant-creator:port-rule-to-languages
```

Pass the three required arguments, plus `outputDir` unless the working directory is where the variants should land. One language per entry: `"Go and Java"` would port a single language named after the whole phrase, and the script rejects it.

`referencesDir` must be a resolved absolute path, and resolving it is your job because no workflow script can expand a variable. Try these in order, first hit wins — the `-d` is the point, since a bare `ls` prints the names of the files inside the directory rather than the directory itself, leaving nothing to copy:

1. **Claude Code** — `ls -d -- "${CLAUDE_PLUGIN_ROOT}/skills/semgrep-rule-variant-creator/references"`
2. **Codex** — the same command with `${CODEX_PLUGIN_ROOT}`, if that variable is set instead
3. **Neither set** — `find ~/.claude ~/.codex . -type d -path '*/semgrep-rule-variant-creator/skills/*/references' -print -quit 2>/dev/null`

Then confirm the directory that printed holds both reference files, with `ls -1 -- "<that path>"`, and pass the path exactly as printed. If all three come back empty, stop and say so rather than assembling a path by hand: the script rejects a relative path and an unexpanded token, but a hand-built absolute path that happens not to exist clears every guard it has, and the run then reports every language as passed having read no guidance at all.

```json
{
  "rulePath": "<path to the rule being ported>",
  "languages": ["Go", "Java"],
  "referencesDir": "<the absolute path the ls above printed>",
  "outputDir": "<where the variant directories should land>"
}
```

A workflow script cannot expand `{baseDir}` or `${CLAUDE_PLUGIN_ROOT}`, and has no filesystem access to notice that it did not; nor does an installed plugin sit inside the user's project. That makes `referencesDir` the only route by which the references below reach the phase agents. The script rejects a run that omits it, and one that passes a token instead of a path, rather than porting without them — a port made without this guidance still reports every language as passed. `outputDir` is the one optional argument, defaulting to the working directory, which is rarely what you want inside a repository.

The workflow reads the rule once, runs each language through the full cycle independently, and reports which languages passed, which failed validation, which it judged not applicable, which Semgrep cannot analyse at all, and which it stopped on — an unrecognised language key, two entries resolving to one directory, or a refuter that never reported back. A stop names what to change and will happen again on a re-run, which is what separates it from an agent that died. The rule travels as a path, not as text: every phase reads the file, because an agent asked to repeat a rule back verbatim does not — one HTML-escaped `<` and `>` and broke the `<... ...>` operator for every phase downstream.

If a run is interrupted while the session is still alive — you stopped it, or an agent hit a terminal error — relaunch it with `Workflow({scriptPath: "…", resumeFromRunId: "<runId>", args: {…}})`, passing the same arguments again. Arguments are not saved with a run, so a resume that omits them fails the pre-flight check above before replaying anything; with them, finished languages replay from cache and only the unfinished ones re-run.

Resume is same-session only, which rules it out for the interruption a long port is most likely to hit: a session limit ends the session, and runs are stored under that session's own directory, so the next session cannot reach them. Nor is an unresolvable run id an error — the workflow starts from scratch under that id and re-runs every language at full cost, with nothing saying so. Check the id is still there before counting on a resume:

```
ls -d ~/.claude/projects/*/*/subagents/workflows/*/
```

That is where runs land today rather than a documented interface, so an empty result may mean the layout moved rather than that the run is gone. The safe reading is the same either way: if you cannot confirm the id, or the session ended, re-invoke with the same arguments and point `outputDir` somewhere fresh. The script never deletes a directory, so a language that flipped to `NOT_APPLICABLE` on the second run leaves the first run's variant behind.

The script is `workflows/port-rule-to-languages.js` at the plugin root. It pins a reasoning effort per phase — cheap to read the rule, highest for translation and for the fix-until-green loop — and encodes the phase order, so a rule cannot be written before the tests that specify it. It also keeps the two decisions that have no oracle out of any single agent's hands: a `NOT_APPLICABLE` verdict goes to an independent refuter before the language is dropped, and failed validation is retried up to three times rather than trusting one agent to iterate until green.

Run the phases by hand when porting to a single language and you want to stay in the loop, or when a port is already half-finished and only one phase remains. The workflow is the only delegation a port needs: one agent to read the rule, and four per language when the port goes green first try — a refuted verdict adds one, and so does each validation retry. Nothing else here is large or independent enough to justify its own agent, so running a phase by hand means doing it yourself rather than handing it to a subagent.

## The four phases

Every language runs all four before its variant is finished. A language that fails validation is unfinished; a language judged not applicable produces no directory.

**1. Applicability analysis** — decide whether the pattern belongs in the target language at all: does the vulnerability class exist there, is there an equivalent construct for each source, sink, and sanitizer, and would the ported rule detect real risk rather than a surface syntax match? The verdict is `APPLICABLE`, `APPLICABLE_WITH_ADAPTATION`, or `NOT_APPLICABLE`. `NOT_APPLICABLE` is the one verdict nothing downstream can contradict — it produces no tests, no rule, and no directory — so it earns a second opinion before you act on it. A separate question, answered by running Semgrep: can Semgrep read this language at all? Perl has no frontend and Elixir's parser is Pro-only; in both cases the bug class is present while the rule is ungradeable, which is a different finding from `NOT_APPLICABLE`, a claim that the bug class is absent. Worked examples of each verdict are in [applicability-analysis.md]({baseDir}/references/applicability-analysis.md).

**2. Test creation** — write the test file first, in idiomatic target-language code. At least two `ruleid:` cases and two `ok:` cases, each annotation on the line immediately above the code it grades. Include the safe form that is the language's own idiom for doing the thing correctly, since that is the false positive a port most often invents.

**3. Rule translation** — dump the AST for the target language and translate against what it shows, because pattern shape follows AST shape rather than source resemblance. Keep the original's detection intent and mode; change the id to `<original-id>-<language>` and the `languages` key, and add `original-rule` and `ported-from` metadata. See [language-syntax-guide.md]({baseDir}/references/language-syntax-guide.md).

**4. Validation** — `semgrep --test` is the acceptance criterion, and it must report that all tests passed. Missed lines mean the pattern is narrower than the vulnerability; incorrect lines mean it is broader. The test file is the specification, so fix the rule to satisfy it. Stopping while tests still fail leaves the language unfinished, not done. [workflow.md]({baseDir}/references/workflow.md) covers reading a test failure and troubleshooting a pattern that will not match or taint that will not propagate.

The acceptance criterion is one specific Semgrep: the version recorded when the rule was read. Switching binaries to get a green is the failure this guards against — an agent that could not pass its Elixir tests installed the last OSS build shipping the Elixir parser and reported its genuine "All tests passed" for a port that is red here. Two other greens mean nothing: a rule Semgrep *skipped* still ends its run in "All tests passed", and so does a test file whose extension Semgrep does not associate with the rule's language, since it graded zero tests either way.

## Output

One directory per applicable language, holding the ported rule and its test file:

```
python-command-injection-go/
├── python-command-injection-go.yaml
└── python-command-injection-go.go
```

`All tests passed` means the rule and its test file agree with each other. It is not evidence that the vulnerability class is exploitable in the target language, since the same cycle wrote both, so treat a finished variant as a candidate for review rather than a validated rule.

## Scope and reporting

Port the rule you were handed to the languages you were asked for. Do not repair the original, widen it to catch a nearby bug class, or add a language nobody named; if the original looks wrong or an obvious target is missing, say so in one sentence and carry on with the port as asked. Every language you were given gets finished — a port is done when its tests pass, not when its files exist.

Keep prose short and spend it on the result. Before the first tool call, say in one sentence what you are about to do. While a port runs, speak up when a verdict changes, when the target needs a pattern shape the original does not have, or when the tests will not go green — not on every `semgrep --test` iteration. Then lead with the outcome: the first sentence says which languages passed, which failed validation, which were not applicable, and which Semgrep cannot analyse, with the detail after it. Correct an earlier statement when the error changes the rule, the verdict, or what to do next, then keep going; a slip that changes nothing needs no note.

Rule and test files are the size of the problem. A test file earns its length from distinct constructs and distinct safe forms rather than restatements of the same case, and neither file needs comments repeating what the code already says.

## Shortcuts to refuse

| Rationalisation | Why it fails | Do this instead |
|-----------------|--------------|-----------------|
| "Pattern structure is identical" | ASTs differ across languages | Always dump the AST for the target language |
| "Same vulnerability, same detection" | Data flow differs between languages | Analyse target-language idioms |
| "The rule doesn't need tests since the original worked" | Language edge cases differ | Write new test cases for the target |
| "Skip applicability — it obviously applies" | Some patterns are language-specific | Complete the applicability analysis first |
| "I'll create all variants, then test" | Errors compound and get hard to debug | Finish each language before the next |
| "The library equivalent is close enough" | Surface similarity hides differences | Verify the API semantics match |
| "Just translate the syntax 1:1" | Languages have different idioms | Research target-language patterns |
| "Most tests pass" | A partial rule reports partial truth | `All tests passed`, or the port is unfinished |
| "An older semgrep still parses this language" | A green nobody can reproduce on the semgrep the rule must run under | Report the failing output and say the parser is Pro-only |
| "The class exists there, so the rule ports" | Semgrep has no Perl frontend and Elixir's is Pro-only; taint no-ops silently | Confirm semgrep can read the language before porting |
| "Semgrep said all tests passed" | It says that over zero graded tests, for a rule it skipped or a file it never matched | Check the rule ran and the test file's extension matches |

## Quick reference

| Task | Command |
|------|---------|
| Run tests | `semgrep --test --config rule.yaml test-file` |
| Validate YAML | `semgrep --validate --config rule.yaml` |
| Dump AST | `semgrep --dump-ast -l <lang> <file>` |
| Debug taint flow | `semgrep --dataflow-traces -f rule.yaml file` |

## Documentation

- [Pattern Syntax](https://semgrep.dev/docs/writing-rules/pattern-syntax) — metavariables and matching
- [Pattern Examples](https://semgrep.dev/docs/writing-rules/pattern-examples) — per-language references, the most useful page when translating
- [Testing Rules](https://semgrep.dev/docs/writing-rules/testing-rules) — annotation semantics
- [Trail of Bits Testing Handbook](https://appsec.guide/docs/static-analysis/semgrep/advanced/) — advanced taint patterns
