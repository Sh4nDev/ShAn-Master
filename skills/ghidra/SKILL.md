---
name: ghidra
description: Use when reverse engineering a binary with Ghidra's headless analyzer — decompile executables, extract functions, strings, and symbols, and analyze call graphs without the GUI.
---

# Ghidra Headless Analysis

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Automated reverse engineering through Ghidra's `analyzeHeadless` tool: import a binary, run analysis, decompile to C, and extract what's useful — no GUI involved.

## Quick reference

| Task | Command |
|------|---------|
| Full analysis, all exports | `ghidra-analyze.sh -s ExportAll.java -o ./output binary` |
| Decompile to C | `ghidra-analyze.sh -s ExportDecompiled.java -o ./output binary` |
| List functions | `ghidra-analyze.sh -s ExportFunctions.java -o ./output binary` |
| Extract strings | `ghidra-analyze.sh -s ExportStrings.java -o ./output binary` |
| Call graph | `ghidra-analyze.sh -s ExportCalls.java -o ./output binary` |
| Export symbols | `ghidra-analyze.sh -s ExportSymbols.java -o ./output binary` |
| Locate Ghidra | `find-ghidra.sh` |

## Prerequisites

- **Ghidra** installed (macOS: `brew install --cask ghidra`)
- **Java**, OpenJDK 17 or newer

The skill searches common installation paths automatically. For a non-standard location, set the `GHIDRA_HOME` environment variable.

## The wrapper script

```bash
./scripts/ghidra-analyze.sh [options] <binary>
```

It handles project creation and cleanup, presenting a simpler interface than raw `analyzeHeadless`.

**Options:**

- `-o, --output <dir>` — output directory for results (default: current dir)
- `-s, --script <name>` — post-analysis script to run (repeatable)
- `-a, --script-args <args>` — arguments for the last specified script
- `--script-path <path>` — additional script search path
- `-p, --processor <id>` — processor/architecture, e.g. `x86:LE:32:default`
- `-c, --cspec <id>` — compiler spec, e.g. `gcc`, `windows`
- `--no-analysis` — skip auto-analysis (faster, less information)
- `--timeout <seconds>` — analysis timeout per file
- `--keep-project` — keep the Ghidra project after analysis
- `--project-dir <dir>` — project directory (default: /tmp)
- `--project-name <name>` — project name (default: auto-generated)
- `-v, --verbose` — verbose output

## Built-in export scripts

### ExportAll.java

The comprehensive export: runs every other export and writes a summary. Best first move on an unknown binary.

**Outputs:** `{name}_summary.txt` (architecture, memory sections, function counts), `{name}_decompiled.c` (all functions as C), `{name}_functions.json` (signatures and calls), `{name}_strings.txt` (all strings found), `{name}_interesting.txt` (functions matching security-relevant patterns).

```bash
./scripts/ghidra-analyze.sh -s ExportAll.java -o ./analysis firmware.bin
```

### ExportDecompiled.java

Decompiles every function to C pseudocode → `{name}_decompiled.c`.

```bash
./scripts/ghidra-analyze.sh -s ExportDecompiled.java -o ./output program.exe
```

### ExportFunctions.java

Function list as JSON — addresses, signatures, parameters, call relationships → `{name}_functions.json`:

```json
{
  "program": "example.exe",
  "architecture": "x86",
  "functions": [
    {
      "name": "main",
      "address": "0x00401000",
      "size": 256,
      "signature": "int main(int argc, char **argv)",
      "returnType": "int",
      "callingConvention": "cdecl",
      "isExternal": false,
      "parameters": [{"name": "argc", "type": "int"}, ...],
      "calls": ["printf", "malloc", "process_data"],
      "calledBy": ["_start"]
    }
  ]
}
```

### ExportStrings.java

All strings, ASCII and Unicode, with addresses → `{name}_strings.json`.

```bash
./scripts/ghidra-analyze.sh -s ExportStrings.java -o ./output malware.exe
```

### ExportCalls.java

The function call graph → `{name}_calls.json`, including the full caller/callee graph, potential entry points (functions nothing calls), and the most frequently called functions.

### ExportSymbols.java

Every symbol — imports, exports, internal → `{name}_symbols.json`.

## Common workflows

**An unknown binary:**

```bash
mkdir -p ./analysis
./scripts/ghidra-analyze.sh -s ExportAll.java -o ./analysis unknown_binary

cat ./analysis/unknown_binary_summary.txt        # orient from the summary first
cat ./analysis/unknown_binary_interesting.txt    # crypto, network, dangerous functions
grep -A 50 "encrypt" ./analysis/unknown_binary_decompiled.c
```

**Firmware** — name the architecture explicitly:

```bash
./scripts/ghidra-analyze.sh \
    -p "ARM:LE:32:v7" \
    -s ExportAll.java \
    -o ./firmware_analysis \
    firmware.bin
```

**Quick function listing** — skip analysis for speed, parse with jq:

```bash
./scripts/ghidra-analyze.sh --no-analysis -s ExportFunctions.java -o . program
cat program_functions.json | jq '.functions[] | "\(.address): \(.name)"'
```

**Hunting patterns** in decompiled output:

```bash
grep -n "password\|secret\|key" output_decompiled.c
grep -n "strcpy\|sprintf\|gets" output_decompiled.c
```

**Many binaries at once:**

```bash
for bin in ./samples/*; do
    name=$(basename "$bin")
    ./scripts/ghidra-analyze.sh -s ExportAll.java -o "./results/$name" "$bin"
done
```

## Processor IDs for `-p`

| Architecture | Processor ID |
|-------------|--------------|
| x86 32-bit | `x86:LE:32:default` |
| x86 64-bit | `x86:LE:64:default` |
| ARM 32-bit | `ARM:LE:32:v7` |
| ARM 64-bit | `AARCH64:LE:64:v8A` |
| MIPS 32-bit | `MIPS:BE:32:default` or `MIPS:LE:32:default` |
| PowerPC | `PowerPC:BE:32:default` |

List everything available:

```bash
ls "$(dirname $(./scripts/find-ghidra.sh))/../Ghidra/Processors/"
```

## Troubleshooting

**Ghidra not found:**

```bash
./scripts/find-ghidra.sh
export GHIDRA_HOME=/path/to/ghidra_11.x_PUBLIC   # non-standard location
./scripts/ghidra-analyze.sh ...
```

**Analysis too slow:** cap it with `--timeout 300`, or skip analysis for a quick export (`--no-analysis -s ExportSymbols.java`).

**Out of memory:** edit the `analyzeHeadless` script, or `export MAXMEM=4G`.

**Wrong architecture detected:** specify the processor yourself, e.g. `-p "ARM:LE:32:v7"`.

## Tips

1. Start with ExportAll.java — everything at once, and the summary orients you.
2. Read interesting.txt early; security-relevant functions are highlighted for you.
3. Parse the JSON exports with jq; they're designed to be machine-readable.
4. Decompilation isn't perfect — treat it as a guide and cross-check against disassembly.
5. Large binaries take time; `--timeout` and `--no-analysis` keep quick scans quick.
