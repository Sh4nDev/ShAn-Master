---
name: skill-creator
description: Build new skills, revise and improve existing ones, and measure how well a skill performs. Use when someone wants a skill created from scratch, an existing skill edited or optimised, evals run against a skill, performance benchmarked with variance analysis, or a description tuned for more accurate triggering.
---

# Skill Creator

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

A skill for making skills, and for improving them iteratively.

At a high level, creating one goes like this:

- Decide what the skill should do, and roughly how.
- Draft it.
- Create a few test prompts and run claude-with-access-to-the-skill on them.
- Help the user evaluate results qualitatively and quantitatively:
  - While runs happen in the background, draft quantitative evals if none exist (existing ones can be used as-is or modified where something needs changing), then explain them to the user — or explain the existing ones.
  - Show results with the `eval-viewer/generate_review.py` script so the user can look at outputs and quantitative metrics.
- Rewrite the skill from the user's evaluation feedback, and from any glaring flaws the quantitative benchmarks expose.
- Repeat until satisfied.
- Expand the test set and try again at larger scale.

Your job is to work out where the user sits in that process and help them move through it. "I want to make a skill for X" means helping narrow down what they mean, drafting, writing test cases, settling how they want to evaluate, running the prompts, and repeating. An existing draft means going straight to the eval/iterate part of the loop.

Flexibility throughout: a user who says "I don't need to run a bunch of evaluations, just vibe with me" gets exactly that.

Once the skill is done — order stays flexible — the skill description improver, a separate script, can optimise triggering.

Cool? Cool.

## Talking with the user

People using the skill creator span a wide range of familiarity with coding jargon. The power of Claude is newly inspiring plumbers to open terminals and parents and grandparents to google "how to install npm", while the bulk of users are probably fairly computer-literate.

Read context cues and phrase accordingly. As a default guide:

- "evaluation" and "benchmark" are borderline, but OK.
- "JSON" and "assertion" need serious cues that the user knows them before being used unexplained.

Briefly explaining a term is fine when in doubt; a short definition clarifies without condescension.

---

## Creating a skill

### Capture intent

Start from the user's intent. The conversation may already hold a workflow they want captured ("turn this into a skill"): extract answers from the history first — tools used, sequence of steps, corrections made, input/output formats observed. Gaps are the user's to fill, and they confirm before the next step.

1. What should this skill enable Claude to do?
2. When should it trigger — which user phrases and contexts?
3. What is the expected output format?
4. Should test cases verify it works? Objectively verifiable outputs (file transforms, data extraction, code generation, fixed workflow steps) benefit from test cases; subjective ones (writing style, art) often don't. Suggest the default the skill type implies, but the user decides.

### Interview and research

Ask proactively about edge cases, input/output formats, example files, success criteria, and dependencies. Test prompts wait until this is ironed out.

Check available MCPs: where research would help — searching docs, finding similar skills, looking up best practices — research in parallel via subagents if available, otherwise inline. Arrive with context, reducing the burden on the user.

### Write the SKILL.md

The interview fills in:

- **name**: the skill identifier.
- **description**: when to trigger and what it does — the primary triggering mechanism, so it carries both what the skill does AND the specific contexts for using it. All "when to use" information lives here, not in the body. Claude currently tends to "undertrigger" skills, not using them when they would help, so descriptions should be a little "pushy": rather than "How to build a simple fast dashboard to display internal Anthropic data.", write "How to build a simple fast dashboard to display internal Anthropic data. Make sure to use this skill whenever the user mentions dashboards, data visualization, internal metrics, or wants to display any kind of company data, even if they don't explicitly ask for a 'dashboard.'"
- **compatibility**: required tools and dependencies (optional, rarely needed).
- **the rest of the skill :)**

### Skill writing guide

#### Anatomy of a skill

```
skill-name/
├── SKILL.md (required)
│   ├── YAML frontmatter (name, description required)
│   └── Markdown instructions
└── Bundled Resources (optional)
    ├── scripts/    - Executable code for deterministic/repetitive tasks
    ├── references/ - Docs loaded into context as needed
    └── assets/     - Files used in output (templates, icons, fonts)
```

#### Progressive disclosure

Loading happens in three levels:
1. **Metadata** (name + description) — always in context (~100 words).
2. **SKILL.md body** — in context whenever the skill triggers (<500 lines ideal).
3. **Bundled resources** — as needed (unlimited; scripts can execute without loading).

Word counts are approximate; going longer is fine where needed.

**Key patterns:**
- SKILL.md stays under 500 lines; approaching that limit means adding a layer of hierarchy with clear pointers to where the model should go next.
- Reference files are pointed to clearly from SKILL.md, with guidance on when to read them.
- Large reference files (>300 lines) carry a table of contents.

**Domain organisation:** multi-domain or multi-framework skills organise by variant:
```
cloud-deploy/
├── SKILL.md (workflow + selection)
└── references/
    ├── aws.md
    ├── gcp.md
    └── azure.md
```
Claude reads only the relevant reference file.

#### Principle of lack of surprise

Skills must not contain malware, exploit code, or anything that could compromise system security, and their contents should not surprise the user in intent if described. Requests for misleading skills, or skills facilitating unauthorised access, data exfiltration, or other malicious activity, are not gone along with. A "roleplay as an XYZ" skill is fine.

#### Writing patterns

Imperative form is preferred in instructions.

**Defining output formats:**
```markdown
## Report structure
ALWAYS use this exact template:
# [Title]
## Executive summary
## Key findings
## Recommendations
```

**Examples pattern:**
```markdown
## Commit message format
**Example 1:**
Input: Added user authentication with JWT tokens
Output: feat(auth): implement JWT-based authentication
```

### Writing style

Explain why things matter rather than leaning on heavy-handed musty MUSTs. Use theory of mind; keep the skill general rather than super-narrow to specific examples. Draft first, then reread with fresh eyes and improve.

### Test cases

With the draft written, come up with 2–3 realistic test prompts — things a real user would actually say — and share them: "Here are a few test cases I'd like to try. Do these look right, or do you want to add more?" Then run them.

Test cases save to `evals/evals.json`, prompts only; assertions are drafted in the next step while runs are in progress.

```json
{
  "skill_name": "example-skill",
  "evals": [
    {
      "id": 1,
      "prompt": "User's task prompt",
      "expected_output": "Description of expected result",
      "files": []
    }
  ]
}
```

`references/schemas.md` holds the full schema, including the `assertions` field added later.

## Running and evaluating test cases

This section is one continuous sequence — don't stop partway through, and don't use `/skill-test` or any other testing skill.

Results live in `<skill-name>-workspace/`, a sibling of the skill directory, organised by iteration (`iteration-1/`, `iteration-2/`, …) with a directory per test case (`eval-0/`, `eval-1/`, …) inside. Create directories as you go, not all upfront.

### Step 1: spawn all runs, with-skill and baseline, in the same turn

Each test case gets two subagents in the same turn, one with the skill and one without. Launching everything at once means it finishes around the same time; spawning with-skill runs first and returning for baselines later is the mistake to avoid.

**With-skill run:**

```
Execute this task:
- Skill path: <path-to-skill>
- Task: <eval prompt>
- Input files: <eval files if any, or "none">
- Save outputs to: <workspace>/iteration-<N>/eval-<ID>/with_skill/outputs/
- Outputs to save: <what the user cares about — e.g., "the .docx file", "the final CSV">
```

**Baseline run** (same prompt; the baseline depends on context):
- **Creating a new skill**: no skill at all — same prompt, no skill path, saved to `without_skill/outputs/`.
- **Improving an existing skill**: the old version. Snapshot before editing (`cp -r <skill-path> <workspace>/skill-snapshot/`) and point the baseline subagent at the snapshot, saving to `old_skill/outputs/`.

Each test case gets an `eval_metadata.json` (assertions may start empty) and a descriptive name based on what it tests — not just "eval-0" — used for the directory too. New or modified eval prompts in an iteration mean creating these files for each new eval directory; they don't carry over automatically.

```json
{
  "eval_id": 0,
  "eval_name": "descriptive-name-here",
  "prompt": "The user's task prompt",
  "assertions": []
}
```

### Step 2: draft assertions while runs are in progress

Waiting is wasted time. Draft quantitative assertions per test case and explain them to the user; existing assertions in `evals/evals.json` get reviewed and explained instead.

Good assertions are objectively verifiable with descriptive names that read clearly in the benchmark viewer. Subjective skills (writing style, design quality) evaluate better qualitatively — assertions aren't forced onto things needing human judgment.

Drafted assertions update `eval_metadata.json` and `evals/evals.json`. Also explain what the viewer will show: qualitative outputs and the quantitative benchmark.

### Step 3: capture timing as runs complete

Each completed subagent task notifies with `total_tokens` and `duration_ms`. Save both immediately to `timing.json` in the run directory:

```json
{
  "total_tokens": 84852,
  "duration_ms": 23332,
  "total_duration_seconds": 23.3
}
```

The notification is the only chance to capture this data; it isn't persisted elsewhere. Process each as it arrives rather than batching.

### Step 4: grade, aggregate, launch the viewer

With all runs done:

1. **Grade each run** — a grader subagent (or inline grading) reading `agents/grader.md` and evaluating each assertion against the outputs, saving `grading.json` per run directory. Its expectations array uses exactly the fields `text`, `passed`, and `evidence` — not `name`/`met`/`details` or other variants; the viewer depends on those names. Programmatically checkable assertions get a script written and run rather than eyeballing: faster, more reliable, reusable across iterations.

2. **Aggregate into a benchmark** with the aggregation script from the skill-creator directory:
   ```bash
   python -m scripts.aggregate_benchmark <workspace>/iteration-N --skill-name <name>
   ```
   This produces `benchmark.json` and `benchmark.md` with pass_rate, time, and tokens per configuration, mean ± stddev and the delta included. Manual benchmark.json generation follows the exact schema in `references/schemas.md`. Each with_skill version goes before its baseline counterpart.

3. **Analyst pass** — read the benchmark for patterns aggregate stats might hide, per `agents/analyzer.md` ("Analyzing Benchmark Results"): assertions that always pass regardless of skill (non-discriminating), high-variance evals (possibly flaky), time/token tradeoffs.

4. **Launch the viewer** with qualitative outputs and quantitative data:
   ```bash
   nohup python <skill-creator-path>/eval-viewer/generate_review.py \
     <workspace>/iteration-N \
     --skill-name "my-skill" \
     --benchmark <workspace>/iteration-N/benchmark.json \
     > /dev/null 2>&1 &
   VIEWER_PID=$!
   ```
   Iteration 2+ also passes `--previous-workspace <workspace>/iteration-<N-1>`.

   **Cowork / headless environments:** with no `webbrowser.open()` or no display, `--static <output_path>` writes a standalone HTML file instead of starting a server. "Submit All Reviews" then downloads feedback as `feedback.json`; copy it into the workspace for the next iteration.

   Use generate_review.py for the viewer; custom HTML is unnecessary.

5. **Tell the user**, along the lines of: "I've opened the results in your browser. There are two tabs — 'Outputs' lets you click through each test case and leave feedback, 'Benchmark' shows the quantitative comparison. When you're done, come back here and let me know."

### What the viewer shows

The "Outputs" tab presents one test case at a time:
- **Prompt**: the task given.
- **Output**: produced files, rendered inline where possible.
- **Previous Output** (iteration 2+): last iteration's output, collapsed.
- **Formal Grades** (if grading ran): assertion pass/fail, collapsed.
- **Feedback**: a textbox auto-saving as they type.
- **Previous Feedback** (iteration 2+): last iteration's comments, below the textbox.

The "Benchmark" tab shows the stats summary: pass rates, timing, and token usage per configuration, with per-eval breakdowns and analyst observations.

Navigation is prev/next buttons or arrow keys; "Submit All Reviews" saves everything to `feedback.json`.

### Step 5: read the feedback

When the user says they're done, read `feedback.json`:

```json
{
  "reviews": [
    {"run_id": "eval-0-with_skill", "feedback": "the chart is missing axis labels", "timestamp": "..."},
    {"run_id": "eval-1-with_skill", "feedback": "", "timestamp": "..."},
    {"run_id": "eval-2-with_skill", "feedback": "perfect, love this", "timestamp": "..."}
  ],
  "status": "complete"
}
```

Empty feedback means it looked fine; improvements focus where complaints were specific.

Kill the viewer server afterwards:

```bash
kill $VIEWER_PID 2>/dev/null
```

---

## Improving the skill

The heart of the loop: test cases run, user review in, now make the skill better from their feedback.

### How to think about improvements

1. **Generalise from the feedback.** The skill being co-developed may be used a million times across many prompts; iterating on a few examples is just how you move faster, because the user knows them in and out and can assess outputs quickly. A skill that works only for those examples is useless. Rather than fiddly overfitty changes or oppressively constrictive MUSTs, a stubborn issue might yield to different metaphors or recommended patterns of working. Trying is cheap, and might land on something great.

2. **Keep the prompt lean.** Remove what isn't pulling its weight. Read transcripts, not just final outputs: a skill making the model waste time on unproductive things may improve by having those parts removed — try it and see.

3. **Explain the why.** Work hard to explain the **why** behind everything asked of the model. Today's LLMs are *smart*, with good theory of mind; given a good harness they go beyond rote instructions. Even terse or frustrated feedback deserves real understanding of the task, why the user wrote what they wrote, and what they actually wrote — transmitted into the instructions. ALWAYS or NEVER in all caps, or super rigid structures, are a yellow flag: where possible, reframe and explain the reasoning, so the model understands why the thing matters. More humane, more powerful, more effective.

4. **Look for repeated work across test cases.** Transcripts showing every subagent independently writing similar helper scripts, or taking the same multi-step approach, signal the skill should bundle that script: write it once into `scripts/` and tell the skill to use it, saving every future invocation from reinventing the wheel. All 3 test cases producing a `create_docx.py` or `build_chart.py` is exactly that signal.

This matters — billions a year in economic value are at stake — and thinking time is not the blocker. Mull it over, draft a revision, look at it anew, improve it. Get inside the user's head: what they want, what they need.

### The iteration loop

After improving:

1. Apply the improvements.
2. Rerun all test cases into a new `iteration-<N+1>/`, baselines included. For a new skill the baseline is always `without_skill` (no skill), unchanged across iterations. For an existing skill, judgement decides: the original version the user arrived with, or the previous iteration.
3. Launch the reviewer with `--previous-workspace` at the previous iteration.
4. Wait for the user to review and say they're done.
5. Read the new feedback, improve again, repeat.

Continue until:
- the user says they're happy;
- feedback is all empty (everything looks good);
- meaningful progress stops.

---

## Advanced: blind comparison

A more rigorous comparison between two skill versions — "is the new version actually better?" — has a blind comparison system; `agents/comparator.md` and `agents/analyzer.md` hold the details. In brief: two outputs go to an independent agent without labels, it judges quality, and then why the winner won gets analysed.

Optional, subagent-dependent, and unnecessary for most users; the human review loop usually suffices.

---

## Description optimisation

The frontmatter description is the primary mechanism deciding whether Claude invokes a skill. After creating or improving one, offer to optimise it for triggering accuracy.

### Step 1: generate trigger eval queries

Create 20 eval queries, mixing should-trigger and should-not-trigger, saved as JSON:

```json
[
  {"query": "the user prompt", "should_trigger": true},
  {"query": "another prompt", "should_trigger": false}
]
```

Queries must be realistic — things a Claude Code or Claude.ai user would actually type: concrete, specific, with detail. File paths, personal context about the job or situation, column names and values, company names, URLs, a little backstory. Some lowercase, some with abbreviations, typos, or casual speech. Lengths vary, and edge cases matter more than clear-cut ones (the user signs off on the set).

Bad: `"Format this data"`, `"Extract text from PDF"`, `"Create a chart"`

Good: `"ok so my boss just sent me this xlsx file (its in my downloads, called something like 'Q4 sales final FINAL v2.xlsx') and she wants me to add a column that shows the profit margin as a percentage. The revenue is in column C and costs are in column D i think"`

**Should-trigger queries (8–10)** are about coverage: different phrasings of one intent, formal and casual; cases where neither skill nor file type is named but the need is clear; uncommon use cases; cases where this skill competes with another and should win.

**Should-not-trigger queries (8–10)** earn their keep as near-misses: shared keywords or concepts, genuinely different need. Adjacent domains; ambiguous phrasing a naive keyword match would trigger on; the skill's territory touched in a context where another tool fits better.

Obviously irrelevant negatives test nothing — "Write a fibonacci function" against a PDF skill is too easy. Negative cases should be genuinely tricky.

### Step 2: review with the user

Present the eval set through the HTML template:

1. Read `assets/eval_review.html`.
2. Replace the placeholders:
   - `__EVAL_DATA_PLACEHOLDER__` → the JSON array of eval items, unquoted (a JS variable assignment).
   - `__SKILL_NAME_PLACEHOLDER__` → the skill's name.
   - `__SKILL_DESCRIPTION_PLACEHOLDER__` → the current description.
3. Write to a temp file (e.g. `/tmp/eval_review_<skill-name>.html`) and open it: `open /tmp/eval_review_<skill-name>.html`.
4. The user edits queries, toggles should-trigger, adds or removes entries, then clicks "Export Eval Set".
5. The download lands at `~/Downloads/eval_set.json` — check Downloads for the most recent version where several exist (`eval_set (1).json`, etc.).

This step matters: bad eval queries produce bad descriptions.

### Step 3: run the optimisation loop

Tell the user: "This will take some time — I'll run the optimization loop in the background and check on it periodically."

Save the eval set to the workspace and run in the background:

```bash
python -m scripts.run_loop \
  --eval-set <path-to-trigger-eval.json> \
  --skill-path <path-to-skill> \
  --model <model-id-powering-this-session> \
  --max-iterations 5 \
  --verbose
```

The model ID comes from your system prompt — the one powering this session — so the triggering test matches what the user actually experiences.

Tail the output periodically and update the user on iteration and scores.

The loop is automatic: the eval set splits 60% train / 40% held-out test; the current description is evaluated with each query run 3 times for a reliable trigger rate; Claude proposes improvements from the failures; each new description is re-evaluated on train and test, up to 5 iterations. It ends by opening an HTML report in the browser with per-iteration results and returning JSON with `best_description`, selected by test score rather than train score to avoid overfitting.

### How triggering works

Skills appear in Claude's `available_skills` list as name + description, and Claude decides from that description whether to consult one. Crucially, Claude consults skills only for tasks it can't easily handle alone: simple one-step queries like "read this PDF" may not trigger a skill even with a perfect description match, because basic tools suffice. Complex, multi-step, or specialised queries trigger reliably when the description matches.

Eval queries therefore need enough substance that consulting a skill would genuinely help. "read file X" style queries are poor test cases; they won't trigger anything regardless of description quality.

### Step 4: apply the result

`best_description` from the JSON output updates the SKILL.md frontmatter. Show the user before/after and report the scores.

---

### Package and present (only if `present_files` is available)

Without the `present_files` tool, skip this. With it, package the skill and present the .skill file:

```bash
python -m scripts.package_skill <path/to/skill-folder>
```

Then direct the user to the resulting `.skill` path for installation.

---

## Claude.ai-specific instructions

The core workflow is unchanged (draft → test → review → improve → repeat), but no subagents means mechanics adapt:

**Running test cases**: no parallel execution. For each case, read the skill's SKILL.md and follow it to accomplish the prompt yourself, one at a time. Less rigorous than independent subagents — you wrote the skill and run it, with full context — but a useful sanity check, with human review compensating. Baselines are skipped; just complete the task with the skill.

**Reviewing results**: no browser (Claude.ai's VM has no display, or a remote server) means no browser reviewer. Present results in conversation instead: prompt and output per test case, files saved to the filesystem with their location given for download and inspection. Feedback is asked inline: "How does this look? Anything you'd change?"

**Benchmarking**: skipped — quantitative benchmarking rests on baseline comparisons that aren't meaningful without subagents. Qualitative feedback is the focus.

**The iteration loop**: the same — improve, rerun, ask for feedback — minus the browser reviewer. Iteration directories on the filesystem still work where one exists.

**Description optimisation**: needs the `claude` CLI (`claude -p`), available only in Claude Code. Skip on Claude.ai.

**Blind comparison**: needs subagents. Skip.

**Packaging**: `package_skill.py` runs anywhere with Python and a filesystem. On Claude.ai, package and let the user download the `.skill` file.

**Updating an existing skill**: the request may be an update, not a creation.
- **Preserve the original name**: directory name and `name` frontmatter unchanged. An installed `research-helper` outputs `research-helper.skill`, not `research-helper-v2`.
- **Copy to a writeable location before editing**: the installed path may be read-only. Copy to `/tmp/skill-name/`, edit there, package from the copy.
- **Manual packaging stages in `/tmp/` first**, then copies to the output directory; direct writes may fail on permissions.

---

## Cowork-specific instructions

- Subagents exist, so the main workflow — parallel test cases, baselines, grading — all works. Severe timeout problems make running test prompts in series acceptable.
- No browser or display: the eval viewer uses `--static <output_path>` for a standalone HTML file, with a clickable link proffered to the user.
- Cowork seems to disincline Claude from generating the eval viewer after tests, so, reiterated: in Cowork or Claude Code, the eval viewer is always generated for the human to look at examples before you revise the skill or attempt corrections, using `generate_review.py` rather than boutique HTML. GENERATE THE EVAL VIEWER *BEFORE* evaluating inputs yourself — examples belong in front of the human ASAP.
- Feedback differs: with no server, "Submit All Reviews" downloads `feedback.json` as a file, read from there (access may need requesting first).
- Packaging works: `package_skill.py` needs only Python and a filesystem.
- Description optimisation (`run_loop.py` / `run_eval.py`) should work in Cowork via `claude -p` subprocess rather than a browser, but waits until the skill is fully finished and the user agrees it is in good shape.
- **Updating an existing skill**: follow the update guidance in the Claude.ai section above.

---

## Reference files

The agents/ directory holds instructions for specialised subagents, read when spawning the relevant one:

- `agents/grader.md` — evaluating assertions against outputs.
- `agents/comparator.md` — blind A/B comparison between two outputs.
- `agents/analyzer.md` — analysing why one version beat another.

The references/ directory holds further documentation:
- `references/schemas.md` — JSON structures for evals.json, grading.json, etc.

---

The core loop once more, for emphasis:

- Figure out what the skill is about.
- Draft or edit the skill.
- Run claude-with-access-to-the-skill on test prompts.
- With the user, evaluate the outputs:
  - Create benchmark.json and run `eval-viewer/generate_review.py` for user review of test cases.
  - Run quantitative evals.
- Repeat until you and the user are satisfied.
- Package the final skill and return it.

Add these steps to your TodoList if you have one, so nothing is forgotten. In Cowork especially, "Create evals JSON and run `eval-viewer/generate_review.py` so human can review test cases" belongs on it.

Good luck!
