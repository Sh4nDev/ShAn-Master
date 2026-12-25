---
name: binary-ninja-mcp-analysis
description: Binary Ninja IL documentation plus guidance on using its MCP server for binary analysis and reverse engineering
license: MIT
metadata:
  opencode/autoinvoke: true
  author: xpn
  version: "0.1.0"
  category: security
---

# Analysing binaries through Binary Ninja's MCP server

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## When this applies

Reach for it when Binary Ninja, via the BinjaMCP server, is the tool
for analysing a binary. That covers:

- Loading and analysing binary files (ELF, PE, Mach-O, and so on)
- Decompiling functions and making sense of decompiler output
- Reading Binary Ninja Intermediate Language (BNIL) at any level —
  LLIL, MLIL or HLIL
- Reverse engineering functions, following control flow, tracing data
  flow
- Annotating as you go: renaming functions and variables, comments,
  applied types
- Hunting strings, imports, exports and cross-references
- Understanding a binary's layout — sections, segments, symbols

## When it does not

Leave it aside when the task involves no binary analysis or reverse
engineering in Binary Ninja. Writing Binary Ninja plugins in Python
(rather than using the MCP server) makes the MCP tool reference
irrelevant, though the BNIL documentation still helps.

Never use it unless the MCP server is actually available and the task
really touches Binary Ninja's analysis capabilities. A purely
theoretical question does not qualify.

## Runtime setup

Configure Codex directly with a `mcp_servers.binary_ninja_mcp` entry
for `fosdickio/binary_ninja_mcp`. Use `command = "npx"` with
`args = ["-y", "binary-ninja-mcp", "--host", "localhost", "--port", "9009"]`
unless the Binary Ninja plugin listens somewhere else. This plugin
neither installs, starts nor wraps the MCP server. Before any live
analysis workflow, confirm the Binary Ninja MCP tools show up under
`/mcp`.

## Vocabulary

- **BNIL** — Binary Ninja Intermediate Language, the family of ILs
  Binary Ninja works in.
- **LLIL** — Low Level IL. Nearest to assembly; registers, flags and
  memory addresses.
- **MLIL** — Medium Level IL. Registers become variables, types attach,
  constants propagate.
- **HLIL** — High Level IL. Decompiler output with control flow
  recovered (if/while/for/switch).
- **SSA** — Static Single Assignment: each variable written exactly
  once, with versions tracking later modifications.
- **BinaryView (bv)** — the top-level object representing a loaded
  binary.
- **Function** — a function Binary Ninja identified, reached by its
  start address.
- **BasicBlock** — a straight-line run of instructions with one entry
  and one exit.
- **Cross-reference (xref)** — a reference from one address to another,
  code or data.

## What the MCP server offers

BinjaMCP's tools group like this:

| Group | Tools | For |
|---|---|---|
| Lifecycle | `load_binary`, `list_loaded_binaries`, `close_binary` | Loading and managing binaries |
| Functions | `list_functions`, `search_functions`, `get_function_info`, `get_function_type` | Finding and inspecting functions |
| IL / decompilation | `decompile_function`, `get_hlil`, `get_mlil`, `get_llil`, `get_disassembly` | Reading code at different abstraction levels |
| Strings | `list_strings`, `search_strings` | Finding string data |
| Cross-refs | `get_xrefs_to`, `get_xrefs_from`, `get_function_callers`, `get_function_callees` | Tracing references and call graphs |
| Imports/exports | `list_imports`, `search_imports`, `list_exports` | Inspecting symbol tables |
| Structure | `list_sections`, `list_segments` | Understanding layout |
| Annotation | `rename_function`, `rename_variable`, `set_comment`, `set_function_comment`, `set_function_type` | Marking up the binary |
| Variables/data | `list_variables`, `list_data_variables`, `get_data_var_at`, `get_basic_blocks` | Variables, globals, CFG |
| Raw data | `read_bytes` | Reading raw memory |

## Picking an IL level

- **HLIL** (`decompile_function` / `get_hlil`): start here for initial
  understanding. Control flow comes back as if/while/for/switch, which
  suits vulnerability analysis, logic review and the broad picture.
  Bear in mind it is tree-based, so nested expressions can bury
  instructions.
- **MLIL** (`get_mlil`): the precise view. Variables carry types,
  constants are propagated, call parameters resolved, and there is less
  folding than HLIL, so linear reading is easier. Preferred for tracing
  data flow.
- **LLIL** (`get_llil`): the low-level view — register and flag
  operations, stack manipulation. Use it when exact instruction
  semantics or flag behaviour matter.
- **Disassembly** (`get_disassembly`): raw native instructions, for
  when IL abstraction loses detail that matters, such as specific
  encodings or alignment.

## A workflow that works

1. **Load** the target with `load_binary`
2. **Survey** the scope: `list_functions`, `list_imports`,
   `list_strings`
3. **Target** the interesting areas with `search_functions` or
   `search_strings`
4. **Analyse**: `decompile_function` for the first picture, then
   `get_mlil` or `get_llil` for precision
5. **Trace** reachability with `get_xrefs_to` and
   `get_function_callers`
6. **Annotate** findings via `rename_function`, `rename_variable`,
   `set_comment`
7. **Iterate**, following cross-references and call graphs deeper

## Spending context wisely

- Search (`search_functions`, `search_strings`, `search_imports`)
  instead of listing everything
- Open with `decompile_function` (HLIL pseudo-C) before dropping to
  lower ILs
- Pull metadata with `get_function_info` (size, callers, callees)
  before reading a whole IL body
- Page through `list_functions` and `list_strings` with
  `offset`/`limit` on large binaries
- For call graphs, `get_function_callers`/`get_function_callees` beat
  raw xref queries

## References

Deeper material lives behind the
[Reference Index](./references/INDEX.md):

* [Reference Index](./references/INDEX.md) — master index of all the
  documentation
* [BNIL Overview](./references/bnil-overview.md) — the IL family,
  notation, and how to read it
* [LLIL Reference](./references/bnil-llil.md) — Low Level IL
  instruction set
* [MLIL Reference](./references/bnil-mlil.md) — Medium Level IL
  instructions, variables and types
* [HLIL Reference](./references/bnil-hlil.md) — High Level IL with
  control-flow recovery
* [Important Concepts](./references/concepts.md) — BinaryView, walking
  IL, SSA, mapping between ILs
* [Cookbook](./references/cookbook.md) — common analysis recipes and
  patterns
* [Annotations](./references/annotations.md) — symbols, types, tags and
  type application
* [MCP Tools Reference](./references/mcp-tools.md) — every BinjaMCP
  server tool
