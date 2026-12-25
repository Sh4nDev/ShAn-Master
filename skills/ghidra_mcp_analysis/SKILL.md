---
name: ghidra-mcp-analysis
description: Use for reverse engineering and binary analysis with LaurieWired/GhidraMCP — Ghidra MCP setup, bridge_mcp_ghidra.py usage, GhidraMCP plugin workflows, decompilation, function/string/import/export/xref analysis, renaming functions/data/variables, setting comments/types/prototypes, or producing Ghidra-backed RE notes.
metadata:
  opencode/autoinvoke: true
  author: "GhostWorks"
---

# Ghidra MCP Analysis

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## What this assumes

The implementation target is **LaurieWired/GhidraMCP**, which consists of:

- a Ghidra extension/plugin exposing a local HTTP server from inside Ghidra, defaulting to `http://127.0.0.1:8080/`
- `bridge_mcp_ghidra.py`, a Python MCP bridge talking to that Ghidra-side HTTP server
- stdio transport by default for Codex MCP, with optional SSE mode for clients that need it

## Setup checklist

1. Install Ghidra and Python 3.
2. Download a LaurieWired/GhidraMCP release ZIP.
3. In Ghidra: `File` → `Install Extensions` → `+` → select the `GhidraMCP-*.zip` release.
4. Restart Ghidra.
5. Enable `GhidraMCPPlugin` under `File` → `Configure` → `Developer`.
6. Optionally set the Ghidra-side HTTP port via `Edit` → `Tool Options` → `GhidraMCP HTTP Server`.
7. Point Codex at the bridge:

```toml
[mcp_servers.ghidra]
command = "python3"
args = [
  "/ABSOLUTE_PATH_TO/GhidraMCP/bridge_mcp_ghidra.py",
  "--ghidra-server",
  "http://127.0.0.1:8080/"
]
```

Restart Codex and confirm the `ghidra` MCP server shows under `/mcp` before attempting live analysis.

## Capabilities, by MCP tool name

| Capability | Tool(s) |
|---|---|
| Current context | `get_current_address`, `get_current_function`, `get_function_by_address` |
| Function listing/search | `list_methods`, `list_functions`, `search_functions_by_name` |
| Classes/namespaces | `list_classes`, `list_namespaces` |
| Decompilation/disassembly | `decompile_function`, `decompile_function_by_address`, `disassemble_function` |
| Imports/exports/segments/data | `list_imports`, `list_exports`, `list_segments`, `list_data_items` |
| Strings | `list_strings`, with optional `filter` |
| Xrefs | `get_xrefs_to`, `get_xrefs_from`, `get_function_xrefs` |
| Renaming | `rename_function`, `rename_function_by_address`, `rename_data`, `rename_variable` |
| Comments | `set_decompiler_comment`, `set_disassembly_comment` |
| Types/prototypes | `set_function_prototype`, `set_local_variable_type` |

## Recommended workflow

1. **Orient.** Confirm Ghidra has the target program open and analyzed. When the user points at something in the UI, `get_current_function` / `get_current_address` locate it. `list_segments`, `list_imports`, `list_exports`, and filtered `list_strings` give initial context.
2. **Survey efficiently.** Prefer `search_functions_by_name` and `list_strings(filter=...)` over dumping everything. Paginate (`offset`, `limit`) on `list_methods`, `list_classes`, `list_imports`, `list_exports`, `list_data_items`, and `list_strings`.
3. **Analyze functions.** Known address → `decompile_function_by_address`; stable symbol name → `decompile_function`. Decompiler output ambiguous, optimized away, or missing low-level detail → `disassemble_function`.
4. **Trace relationships.** Address-oriented tracing via `get_xrefs_to` / `get_xrefs_from`; function-name-oriented via `get_function_xrefs`. Build source → transform → sink chains with exact addresses and function names.
5. **Annotate only with evidence.** Rename via `rename_function_by_address` or `rename_function` once behavior is confirmed. Apply `rename_variable`, `rename_data`, `set_function_prototype`, and `set_local_variable_type` incrementally. Record reasoning at important addresses with `set_decompiler_comment` or `set_disassembly_comment`.
6. **Report.** Include addresses, original names, the new names/comments/types applied, decompiler/disassembly evidence, xref paths, and confidence — keeping confirmed behavior clearly separate from hypotheses.

## Reference loading

`references/workflow.md` holds the LaurieWired/GhidraMCP transport details, tool recipes, and output templates.
