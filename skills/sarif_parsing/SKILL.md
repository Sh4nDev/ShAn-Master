---
name: sarif-parsing
description: >-
  Reads and processes SARIF files produced by static analysis tools such as CodeQL or Semgrep.
  Triggers on "parse sarif", "read scan results", "aggregate findings", "deduplicate
  alerts", or "process sarif output". Covers filtering, deduplication, format conversion, and
  wiring SARIF data into CI/CD. Does NOT run scans — that belongs to the Semgrep or CodeQL skills.
allowed-tools: Bash Read Glob Grep
---

# Working with SARIF Results

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

This skill is about what happens after a scanner has run: reading its SARIF output, analysing it, and turning it into something a pipeline or a person can act on.

## Use it for

- Reading or interpreting scan results stored as SARIF
- Combining findings from several security tools
- Deduplicating or filtering security alerts
- Pulling specific vulnerabilities out of a SARIF file
- Feeding SARIF data into a CI/CD pipeline
- Converting SARIF into another format

## Not for

- Running scans themselves — use the CodeQL or Semgrep skills
- Authoring CodeQL or Semgrep rules — again, their own skills
- Analysing source code directly; SARIF processing starts from existing results
- Triaging findings when there is no SARIF input — that is variant-analysis or audit work

## The shape of a SARIF file

SARIF 2.1.0 is the current OASIS standard, and every file follows the same hierarchy:

```
sarifLog
├── version: "2.1.0"
├── $schema: (optional, enables IDE validation)
└── runs[] (array of analysis runs)
    ├── tool
    │   ├── driver
    │   │   ├── name (required)
    │   │   ├── version
    │   │   └── rules[] (rule definitions)
    │   └── extensions[] (plugins)
    ├── results[] (findings)
    │   ├── ruleId
    │   ├── ruleIndex (index into tool.driver.rules[])
    │   ├── level (OPTIONAL, inherited from the rule when absent)
    │   ├── message.text
    │   ├── locations[]
    │   │   └── physicalLocation
    │   │       ├── artifactLocation.uri
    │   │       └── region (startLine, startColumn, etc.)
    │   ├── fingerprints{}
    │   └── partialFingerprints{}
    └── artifacts[] (scanned files metadata)
```

### Severity does not always sit on the result

`result.level` is optional, and CodeQL leaves it off every result, recording severity on the rule as `defaultConfiguration.level` for the result to inherit. Read `result.level` directly and a CodeQL run scores as clean no matter how many errors it found — which is exactly how a severity gate ends up exiting 0 on a failing repo.

Resolve severity in this order (SARIF 2.1.0, section 3.27.10):

1. A `kind` other than `"fail"` (a pass/notApplicable record) means `"none"`.
2. `result.level`, when present.
3. The matched rule's `defaultConfiguration.level` — join through `ruleIndex` into `runs[].tool.driver.rules[]`, or match `ruleId` against `rules[].id` when the tool omits `ruleIndex`.
4. `"warning"`, the SARIF default.

Every severity query in this skill starts from that resolution. In jq it is the `LEVEL_FN` definition in [{baseDir}/resources/jq-queries.md]({baseDir}/resources/jq-queries.md); in Python it is `resolve_level(result, run)` in [{baseDir}/resources/sarif_helpers.py]({baseDir}/resources/sarif_helpers.py).

### Why fingerprints earn their keep

Without stable fingerprints, findings cannot be tracked across runs:

- **Baseline comparison** — is this new, or seen before?
- **Regression detection** — did this PR introduce new vulnerabilities?
- **Suppression** — ignore this known false positive from now on.

Path-based matching breaks because tools report different paths (`/path/to/project/` versus `/github/workspace/`). Fingerprints instead hash the *content* — code snippet, rule ID, relative location — producing identifiers that stay stable across environments.

## Picking a tool

| Job | Tool | Install / run |
|-----|------|---------------|
| Quick CLI queries | jq | `brew install jq` / `apt install jq` |
| Python scripting, simple | pysarif | `uv run --with pysarif python script.py` |
| Python scripting, advanced | sarif-tools | `uv run --with sarif-tools python script.py` |
| .NET applications | SARIF SDK | NuGet package |
| JavaScript/Node.js | sarif-js | npm package |
| Go applications | garif | `go get github.com/chavacava/garif` |
| Validation | SARIF Validator | sarifweb.azurewebsites.net |

## Strategy 1: quick questions with jq

For rapid exploration and one-off queries:

```bash
# Pretty print the file
jq '.' results.sarif

# Count total findings
jq '[.runs[].results[]] | length' results.sarif

# List all rule IDs triggered
jq '[.runs[].results[].ruleId] | unique' results.sarif

# Severity resolution, needed by every query below that filters on level.
# See resources/jq-queries.md for the annotated version.
LEVEL_FN='
  def rule($run):
    . as $r
    | ($run.tool.driver.rules // []) as $rules
    | (if ($r.ruleIndex | type) == "number" and $r.ruleIndex >= 0
       then $rules[$r.ruleIndex] else null end)
      // first($rules[] | select(.id == $r.ruleId))
      // null;
  def level($run):
    . as $r
    | if ($r.kind // "fail") != "fail" then "none"
      else ($r.level // rule($run).defaultConfiguration.level // "warning") end;
'

# Extract errors only
jq "$LEVEL_FN"'.runs[] as $run | $run.results[] | select(level($run) == "error")' results.sarif

# Get findings with file locations
jq '.runs[].results[] | {
  rule: .ruleId,
  message: .message.text,
  file: .locations[0].physicalLocation.artifactLocation.uri,
  line: .locations[0].physicalLocation.region.startLine
}' results.sarif

# Filter by severity and get count per rule
jq "$LEVEL_FN"'[.runs[] as $run | $run.results[] | select(level($run) == "error")] | group_by(.ruleId) | map({rule: .[0].ruleId, count: length})' results.sarif

# Extract findings for a specific file
jq --arg file "src/auth.py" '.runs[].results[] | select(.locations[].physicalLocation.artifactLocation.uri | contains($file))' results.sarif
```

## Strategy 2: Python with pysarif

For programmatic access through a full object model:

```python
from pysarif import load_from_file, save_to_file

# Load SARIF file
sarif = load_from_file("results.sarif")

# Iterate through runs and results
for run in sarif.runs:
    tool_name = run.tool.driver.name
    print(f"Tool: {tool_name}")

    for result in run.results:
        # pysarif fills a missing result.level with "warning", so .level here is NOT the
        # rule-inherited severity: a CodeQL error (no level on the result, severity on the
        # rule) reads as "warning". Gate severity with Strategy 1's level() or with
        # resolve_level() in resources/sarif_helpers.py, which resolve it from the rule.
        print(f"  {result.rule_id}: {result.message.text}")

        if result.locations:
            loc = result.locations[0].physical_location
            if loc and loc.artifact_location:
                print(f"    File: {loc.artifact_location.uri}")
                if loc.region:
                    print(f"    Line: {loc.region.start_line}")

# Save modified SARIF
save_to_file(sarif, "modified.sarif")
```

## Strategy 3: Python with sarif-tools

For aggregation, reporting, and CI/CD integration:

```python
from sarif import loader

# Load single file
sarif_data = loader.load_sarif_file("results.sarif")

# Or load multiple files
sarif_set = loader.load_sarif_files(["tool1.sarif", "tool2.sarif"])

# Get summary report
report = sarif_data.get_report()

# Get histogram by severity
errors = report.get_issue_type_histogram_for_severity("error")
warnings = report.get_issue_type_histogram_for_severity("warning")

# Filter by severity. sarif-tools hands back raw result dicts, and a result's level may
# live on its rule, so resolve it against the run instead of reading r["level"].
from sarif_helpers import extract_findings, filter_by_level, load_sarif

high_severity = filter_by_level(extract_findings(load_sarif("results.sarif")), "error")
```

Its command line covers the common jobs:

```bash
# Summary of findings
sarif summary results.sarif

# List all results with details
sarif ls results.sarif

# Get results by severity
sarif ls --level error results.sarif

# Diff two SARIF files (find new/fixed issues)
sarif diff baseline.sarif current.sarif

# Convert to other formats
sarif csv results.sarif > results.csv
sarif html results.sarif > report.html
```

## Strategy 4: merging several SARIF files

When results from multiple tools need combining:

```python
import json

from sarif_helpers import deduplicate, extract_findings

def aggregate_sarif_files(sarif_paths: list[str]) -> dict:
    """Combine multiple SARIF files into one."""
    aggregated = {
        "version": "2.1.0",
        "$schema": "https://json.schemastore.org/sarif-2.1.0.json",
        "runs": []
    }

    for path in sarif_paths:
        with open(path) as f:
            sarif = json.load(f)
            aggregated["runs"].extend(sarif.get("runs", []))

    return aggregated

unique = deduplicate(extract_findings(aggregate_sarif_files(["tool1.sarif", "tool2.sarif"])))
```

`deduplicate()` prefers whatever `fingerprints` or `partialFingerprints` the tool supplied, and falls back to hashing the rule ID, the whole normalised path, the line, and the message. Keep the directory in that key: the same rule at the same line in `auth/login.py` and `admin/login.py` is two findings, and a basename-only key throws one of them away.

## Strategy 5: extracting data you can act on

`resources/sarif_helpers.py` handles this with the standard library alone. `extract_findings()` returns `Finding` objects with severity already resolved, and `filter_by_level()`, `sort_by_severity()`, `deduplicate()`, and `diff_findings()` all consume those:

```python
from sarif_helpers import extract_findings, filter_by_level, load_sarif, sort_by_severity

findings = sort_by_severity(extract_findings(load_sarif("results.sarif")))
for f in filter_by_level(findings, "error"):
    print(f"{f.file_path}:{f.start_line} [{f.level}] {f.rule_id}: {f.message}")
```

If you write your own extractor, severity is the part that goes wrong silently:

```python
def resolve_level(result: dict, run: dict) -> str:
    """Severity of a result: its own level, else its rule's default, else "warning"."""
    if result.get("kind", "fail") != "fail":
        return "none"
    if result.get("level"):
        return result["level"]

    rules = run.get("tool", {}).get("driver", {}).get("rules", [])
    index = result.get("ruleIndex")
    rule = rules[index] if isinstance(index, int) and 0 <= index < len(rules) else next(
        (r for r in rules if r.get("id") == result.get("ruleId")), {}
    )
    return rule.get("defaultConfiguration", {}).get("level") or "warning"
```

Some tools put `ruleIndex` on results and others only `ruleId`, so a resolver that joins just one way silently returns the default for every result the other kind of tool produces.

## Pitfalls, and how to get past them

### 1. Paths that do not normalise themselves

Tools report paths differently — absolute, relative, URI-encoded — so `file:///src/a%20b.py` and `src/a b.py` can be the same file. Strip the `file://` scheme, percent-decode, resolve against a base path, and normalise separators before comparing or hashing anything. `normalize_path()` in `resources/sarif_helpers.py` does all four.

### 2. Fingerprints that drift between runs

Fingerprints may stop matching when file paths differ between environments, when a tool version changes its fingerprinting algorithm, or when reformatting shifts line numbers. The defence is to combine several fingerprint strategies:

```python
def compute_stable_fingerprint(result: dict, file_content: str = None) -> str:
    """Compute environment-independent fingerprint."""
    import hashlib

    components = [
        result.get("ruleId", ""),
        result.get("message", {}).get("text", "")[:100],  # First 100 chars
    ]

    # Add code snippet if available
    if file_content and result.get("locations"):
        region = result["locations"][0].get("physicalLocation", {}).get("region", {})
        if region.get("startLine"):
            lines = file_content.split("\n")
            line_idx = region["startLine"] - 1
            if 0 <= line_idx < len(lines):
                # Normalize whitespace
                components.append(lines[line_idx].strip())

    return hashlib.sha256("".join(components).encode()).hexdigest()[:16]
```

### 3. Fields that may simply be absent

Much of SARIF is optional, so access everything defensively:

```python
def safe_get_location(result: dict) -> tuple[str, int]:
    """Safely extract file and line from result."""
    try:
        loc = result.get("locations", [{}])[0]
        phys = loc.get("physicalLocation", {})
        file_path = phys.get("artifactLocation", {}).get("uri", "unknown")
        line = phys.get("region", {}).get("startLine", 0)
        return file_path, line
    except (IndexError, KeyError, TypeError):
        return "unknown", 0
```

### 4. Very large files

Past roughly 100MB, stream instead of loading the whole file:

```python
import ijson  # run via: uv run --with ijson

def stream_results(sarif_path: str):
    """Stream results without loading entire file."""
    with open(sarif_path, "rb") as f:
        # Stream through results arrays
        for result in ijson.items(f, "runs.item.results.item"):
            yield result
```

### 5. Malformed input

Validate before processing, so bad files fail loudly and early:

```bash
# Using ajv-cli
npm install -g ajv-cli
ajv validate -s sarif-schema-2.1.0.json -d results.sarif

# Using Python jsonschema
uv run --with jsonschema python your_script.py   # e.g. the function below
```

```python
from jsonschema import validate, ValidationError
import json

def validate_sarif(sarif_path: str, schema_path: str) -> bool:
    """Validate SARIF file against schema."""
    with open(sarif_path) as f:
        sarif = json.load(f)
    with open(schema_path) as f:
        schema = json.load(f)

    try:
        validate(sarif, schema)
        return True
    except ValidationError as e:
        print(f"Validation error: {e.message}")
        return False
```

## Wiring it into CI/CD

### GitHub Actions

```yaml
- name: Upload SARIF
  uses: github/codeql-action/upload-sarif@v3
  with:
    sarif_file: results.sarif

- name: Check for high severity
  run: |
    # select(.level == "error") counts zero on CodeQL output, which records severity on
    # the rule instead. Resolve the level or the gate passes on a repo full of errors.
    HIGH_COUNT=$(jq '
      def rule($run):
        . as $r
        | ($run.tool.driver.rules // []) as $rules
        | (if ($r.ruleIndex | type) == "number" and $r.ruleIndex >= 0
           then $rules[$r.ruleIndex] else null end)
          // first($rules[] | select(.id == $r.ruleId))
          // null;
      def level($run):
        . as $r
        | if ($r.kind // "fail") != "fail" then "none"
          else ($r.level // rule($run).defaultConfiguration.level // "warning") end;
      [.runs[] as $run | $run.results[] | select(level($run) == "error")] | length
    ' results.sarif)
    if [ "$HIGH_COUNT" -gt 0 ]; then
      echo "Found $HIGH_COUNT high severity issues"
      exit 1
    fi
```

### Failing only on new issues

```python
from sarif import loader

def check_for_regressions(baseline: str, current: str) -> int:
    """Return count of new issues not in baseline."""
    baseline_data = loader.load_sarif_file(baseline)
    current_data = loader.load_sarif_file(current)

    baseline_fps = {get_fingerprint(r) for r in baseline_data.get_results()}
    new_issues = [r for r in current_data.get_results()
                  if get_fingerprint(r) not in baseline_fps]

    return len(new_issues)
```

## Principles to keep

1. **Validate before processing** — check the structure first.
2. **Resolve severity; never read `result.level` raw** — it is optional, and CodeQL always omits it.
3. **Expect optionals** — defensive access everywhere.
4. **Normalise paths early** — tools disagree about path formats.
5. **Fingerprint with more than one strategy** — that is what makes deduplication stable.
6. **Stream big files** — ijson or similar once you pass 100MB.
7. **Aggregate carefully** — preserve tool metadata when combining files.

## Resources bundled with this skill

[{baseDir}/resources/jq-queries.md]({baseDir}/resources/jq-queries.md) holds ready-to-use query templates: 40+ jq queries for common SARIF operations, the `LEVEL_FN` severity resolution every filtering query starts from, and patterns for severity filtering, rule extraction, and aggregation.

[{baseDir}/resources/sarif_helpers.py]({baseDir}/resources/sarif_helpers.py) holds Python utilities: `resolve_level()` for severity from the result or its rule, `normalize_path()` for tool-specific path formats, `compute_fingerprint()` over rule, normalised path, line, and message, and `deduplicate()` for removing duplicates across runs.

Two SARIF fixtures live in [{baseDir}/resources/fixtures]({baseDir}/resources/fixtures): one with severity on the rules only, one with severity on the results. Each contains exactly one error, so a gate can be checked against a known answer before it is trusted.

## Reference links

- [OASIS SARIF 2.1.0 Specification](https://docs.oasis-open.org/sarif/sarif/v2.1.0/sarif-v2.1.0.html)
- [Microsoft SARIF Tutorials](https://github.com/microsoft/sarif-tutorials)
- [SARIF SDK (.NET)](https://github.com/microsoft/sarif-sdk)
- [sarif-tools (Python)](https://github.com/microsoft/sarif-tools)
- [pysarif (Python)](https://github.com/Kjeld-P/pysarif)
- [GitHub SARIF Support](https://docs.github.com/en/code-security/code-scanning/integrating-with-code-scanning/sarif-support-for-code-scanning)
- [SARIF Validator](https://sarifweb.azurewebsites.net/)
