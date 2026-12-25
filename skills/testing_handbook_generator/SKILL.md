---
name: testing-handbook-generator
description: "Builds Claude Code skills out of the Trail of Bits Testing Handbook (appsec.guide): analyses handbook pages and emits SKILL.md files in the shape each skill type demands. Use when creating or refreshing a skill from handbook material, or when the user mentions the testing handbook or appsec.guide. Not for answering security-testing questions — the generated skills handle those."
metadata:
  opencode/autoinvoke: true
---

# Generating Skills from the Testing Handbook

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

This skill creates and maintains Claude Code skills derived from the Trail of Bits Testing Handbook.

## When to invoke it

- New security-testing skills are being created from handbook content
- The user mentions "testing handbook" or "appsec.guide", or asks about generating skills
- Skills need bulk generation or a refresh

**Not for:**

- General security-testing questions (the generated skills answer those)
- Skill creation unrelated to the handbook

## Finding the handbook

The Testing Handbook repository must be available; [discovery.md](discovery.md) has the full details.

**In short:** check `./testing-handbook`, `../testing-handbook`, `~/testing-handbook` → ask the user → clone only as a last resort.

**Repository:** `https://github.com/trailofbits/testing-handbook`

## Workflow at a glance

```
Phase 0: Setup              Phase 1: Discovery
┌─────────────────┐        ┌─────────────────┐
│ Locate handbook │   →    │ Analyze handbook│
│ - Find or clone │        │ - Scan sections │
│ - Confirm path  │        │ - Classify types│
└─────────────────┘        └─────────────────┘
         ↓                          ↓
Phase 3: Generation        Phase 2: Planning
┌─────────────────┐        ┌─────────────────┐
│ TWO-PASS GEN    │   ←    │ Generate plan   │
│ Pass 1: Content │        │ - New skills    │
│ Pass 2: X-refs  │        │ - Updates       │
│ - Write to gen/ │        │ - Present user  │
└─────────────────┘        └─────────────────┘
         ↓
Phase 4: Testing           Phase 5: Finalize
┌─────────────────┐        ┌─────────────────┐
│ Validate skills │   →    │ Post-generation │
│ - Run validator │        │ - Update README │
│ - Test activation│       │ - Update X-refs │
│ - Fix issues    │        │ - Self-improve  │
└─────────────────┘        └─────────────────┘
```

## Scope limits

**Only these locations may be modified:**

- `plugins/testing-handbook-skills/skills/[skill-name]/*` — generated skills, as siblings of testing-handbook-generator
- `plugins/testing-handbook-skills/skills/testing-handbook-generator/*` — self-improvement
- Repository root `README.md` — adding generated skills to the table

**Never modify or analyse:**

- Other plugins (`plugins/property-based-testing/`, `plugins/static-analysis/`, etc.)
- Skills outside this plugin

Do not scan or load into context any skill outside `testing-handbook-skills/`. Generation draws solely on handbook content and resources it references.

## Quick reference

### Handbook section → skill type

| Handbook Section | Skill Type | Template |
|------------------|------------|----------|
| `/static-analysis/[tool]/` | Tool Skill | tool-skill.md |
| `/fuzzing/[lang]/[fuzzer]/` | Fuzzer Skill | fuzzer-skill.md |
| `/fuzzing/techniques/` | Technique Skill | technique-skill.md |
| `/crypto/[tool]/` | Domain Skill | domain-skill.md |
| `/web/[tool]/` | Tool Skill | tool-skill.md |

### Signs a section deserves a skill

| Signal | Indicates |
|--------|-----------|
| `_index.md` with `bookCollapseSection: true` | Major tool/topic |
| Numbered files (00-, 10-, 20-) | Structured content |
| `techniques/` subsection | Methodology content |
| `99-resources.md` or `91-resources.md` | Has external links |

### Signs to skip a section

| Signal | Action |
|--------|--------|
| `draft: true` in frontmatter | Skip section |
| Empty directory | Skip section |
| Template/placeholder file | Skip section |
| GUI-only tool (e.g., `web/burp/`) | Skip section (Claude cannot operate GUI tools) |

## Decision tree

**Starting generation?**

```
├─ Need to analyze handbook and build plan?
│  └─ Read: discovery.md
│     (Handbook analysis methodology, plan format)
│
├─ Spawning skill generation agents?
│  └─ Read: agent-prompt.md
│     (Full prompt template, variable reference, validation checklist)
│
├─ Generating a specific skill type?
│  └─ Read appropriate template:
│     ├─ Tool (Semgrep, CodeQL) → templates/tool-skill.md
│     ├─ Fuzzer (libFuzzer, AFL++) → templates/fuzzer-skill.md
│     ├─ Technique (harness, coverage) → templates/technique-skill.md
│     └─ Domain (crypto, web) → templates/domain-skill.md
│
├─ Validating generated skills?
│  └─ Run: scripts/validate-skills.py
│     Then read: testing.md for activation testing
│
├─ Finalizing after generation?
│  └─ See: Post-Generation Tasks below
│     (Update main README, update Skills Cross-Reference, self-improvement)
│
└─ Quick generation from specific section?
   └─ Use Quick Reference above, apply template directly
```

## Two-pass generation (Phase 3)

Generation runs in **two passes** to avoid forward references — skills pointing at other skills that do not exist yet.

### Pass 1 — content, in parallel

Generate every skill concurrently, **without** its Related Skills section:

```
Pass 1 - Generating 5 skills in parallel:
├─ Agent 1: libfuzzer (fuzzer) → skills/libfuzzer/SKILL.md
├─ Agent 2: aflpp (fuzzer) → skills/aflpp/SKILL.md
├─ Agent 3: semgrep (tool) → skills/semgrep/SKILL.md
├─ Agent 4: harness-writing (technique) → skills/harness-writing/SKILL.md
└─ Agent 5: wycheproof (domain) → skills/wycheproof/SKILL.md

Each agent uses: pass=1 (content only, Related Skills left empty)
```

**Pass 1 agents:**

- Write every section except Related Skills
- Leave the placeholder `## Related Skills\n\n<!-- PASS2: populate after all skills exist -->`
- Report `references: DEFERRED` in their output

### Pass 2 — cross-references, sequentially

Once all Pass 1 agents finish, populate Related Skills:

```
Pass 2 - Populating cross-references:
├─ Read all generated skill names from skills/*/SKILL.md
├─ For each skill, determine related skills based on:
│   ├─ related_sections from discovery (handbook structure)
│   ├─ Skill type relationships (fuzzers → techniques)
│   └─ Explicit mentions in content
└─ Update each SKILL.md's Related Skills section
```

**Pass 2 steps:**

1. Collect generated skill names: `ls -d skills/*/SKILL.md`
2. For each skill, identify related skills from the discovery mapping
3. Replace each placeholder with real links
4. Validate that every cross-reference resolves

### Agent prompt template

**[agent-prompt.md](agent-prompt.md)** holds the full template, including:

- Variable substitution reference (including the `pass` variable)
- Pre-write validation checklist
- Hugo shortcode conversion rules
- Line-count splitting rules
- Error-handling guidance
- Output report format

### Collecting results

After Pass 1, aggregate the output reports and confirm every skill was generated. After Pass 2, run the validator to check cross-references.

### When an agent fails

| Failure Type | Detection | Recovery Action |
|--------------|-----------|-----------------|
| Agent crashed | No output report | Re-run single agent with same inputs |
| Validation failed | Output report shows errors | Check gaps/warnings, manually patch or re-run |
| Wrong skill type | Content doesn't match template | Re-run with corrected `type` parameter |
| Missing content | Output report lists gaps | Accept if minor, or provide additional `related_sections` |
| Pass 2 broken ref | Validator shows missing skill | Check if skill was skipped, update reference |

**Never re-run the whole parallel batch for one failure** — fix individual failures independently.

### Regenerating a single skill

```
# Regenerate single skill (Pass 1 - content only)
"Use testing-handbook-generator to regenerate the {skill-name} skill from section {section_path}"

# Example:
"Use testing-handbook-generator to regenerate the libfuzzer skill from section fuzzing/c-cpp/10-libfuzzer"
```

**Workflow:**

1. Re-read the handbook section for fresh content
2. Apply the appropriate template
3. Write to `skills/{skill-name}/SKILL.md`, overwriting the existing file
4. Re-run Pass 2 for that skill only
5. Validate just it: `uv run scripts/validate-skills.py --skill {skill-name}`

## Where output lands

```
skills/[skill-name]/SKILL.md
```

Each skill gets its own directory (as a sibling of testing-handbook-generator) so supporting files have somewhere to live.

## Quality checklist

Before delivering generated skills:

- [ ] All handbook sections analysed (Phase 1)
- [ ] Plan shown to the user before generation (Phase 2)
- [ ] Parallel agents launched, one per skill (Phase 3)
- [ ] Correct template applied per skill type
- [ ] Validator passes: `uv run scripts/validate-skills.py`
- [ ] Activation testing passed — see [testing.md](testing.md)
- [ ] Main `README.md` updated with the generated-skills table
- [ ] `README.md` Skills Cross-Reference graph updated
- [ ] Self-improvement notes captured
- [ ] User notified with a summary

## Post-generation tasks

### 1. Update the main README

List the generated skills in the repository's main `README.md`, in the same "Available Plugins" table, directly after `testing-handbook-skills`. The author column reads plain `testing-handbook-generator`, with no link.

```markdown
| Plugin | Description | Author |
|--------|-------------|--------|
| ... other plugins ... |
| [testing-handbook-skills](plugins/testing-handbook-skills/) | Meta-skill that generates skills from the Testing Handbook | Paweł Płatek |
| [libfuzzer](plugins/testing-handbook-skills/skills/libfuzzer/) | Coverage-guided fuzzing with libFuzzer for C/C++ | testing-handbook-generator |
| [aflpp](plugins/testing-handbook-skills/skills/aflpp/) | Multi-core fuzzing with AFL++ | testing-handbook-generator |
| [semgrep](plugins/testing-handbook-skills/skills/semgrep/) | Fast static analysis for finding bugs | testing-handbook-generator |
```

### 2. Update the Skills Cross-Reference

Refresh the mermaid graph in `README.md`'s **Skills Cross-Reference** section:

1. Extract each generated skill's `## Related Skills` section
2. Build the graph with nodes grouped by type (Fuzzers, Techniques, Tools, Domain)
3. Add edges from the Related Skills relationships:
   - Solid arrows (`-->`) for primary technique dependencies
   - Dashed arrows (`-.->`) for alternative-tool suggestions
4. Replace the existing mermaid block in README.md

**Edge classification:**

| Relationship | Arrow Style | Example |
|--------------|-------------|---------|
| Fuzzer → Technique | `-->` | `libfuzzer --> harness-writing` |
| Tool → Tool (alternative) | `-.->` | `semgrep -.-> codeql` |
| Fuzzer → Fuzzer (alternative) | `-.->` | `libfuzzer -.-> aflpp` |
| Technique → Technique | `-->` | `harness-writing --> coverage-analysis` |

**Validation:** run `validate-skills.py` afterwards to confirm every referenced skill exists.

### 3. Self-improvement

After each run, reflect on what would make the next one better, capturing improvements to:

- Templates (missing sections, better structure)
- Discovery logic (missed patterns, false positives)
- Content extraction (unhandled shortcodes, formatting issues)

**Process:**

1. Note the issues encountered
2. Identify the patterns behind them
3. Update the relevant files:
   - `SKILL.md` — workflow, decision tree, quick reference
   - `templates/*.md` — template improvements
   - `discovery.md` — detection logic
   - `testing.md` — new validation checks
4. Document the improvement in the commit message

**Example:**

```
Issue: libFuzzer skill missing sanitizer flags table
Fix: Updated templates/fuzzer-skill.md to include ## Compiler Flags section
```

## Example usage

### Full discovery and generation

```
User: "Generate skills from the testing handbook"

1. Locate handbook (check common locations, ask user, or clone)
2. Read discovery.md for methodology
3. Scan handbook at {handbook_path}/content/docs/
4. Build candidate list with types
5. Present plan to user
6. On approval, generate each skill using appropriate template
7. Validate generated skills
8. Update main README.md with generated skills table
9. Update README.md Skills Cross-Reference graph from Related Skills sections
10. Self-improve: note any template/discovery issues for future runs
11. Report results
```

### Single section

```
User: "Create a skill for the libFuzzer section"

1. Read /testing-handbook/content/docs/fuzzing/c-cpp/10-libfuzzer/
2. Identify type: Fuzzer Skill
3. Read templates/fuzzer-skill.md
4. Extract content, apply template
5. Write to skills/libfuzzer/SKILL.md
6. Validate and report
```

## Tips

**Do:**

- Always present the plan before generating
- Match the template to the skill type
- Preserve code blocks exactly
- Validate after generation

**Don't:**

- Generate without user approval
- Skip fetching non-video external resources (use WebFetch)
- Fetch video URLs (YouTube, Vimeo — titles only)
- Include handbook images directly
- Skip validation
- Exceed 500 lines per SKILL.md

---

**First time here?** Start with [discovery.md](discovery.md) for the handbook analysis process.

**Templates:** see the [templates/](templates/) directory.

**Validation:** see [testing.md](testing.md) for the QA methodology.
