---
name: mcp-builder
description: How to build MCP (Model Context Protocol) servers of real quality, giving LLMs well-designed tools for reaching external services. Use when creating an MCP server over an external API or service, in Python with FastMCP or in Node/TypeScript with the MCP SDK.
---

# Building MCP Servers Well

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

An MCP server exists so an LLM can act on an external service through tools that are designed for it. Judge the server by one measure: how effectively it lets the model complete real tasks.

The work falls into four phases.

## Phase 1 — Research and plan

### Design principles to internalise first

**Coverage versus workflow tools.** Broad coverage of an API's endpoints and specialised workflow tools pull in opposite directions. Workflow tools are more convenient for the specific job they encode; comprehensive coverage lets an agent compose operations freely. Which performs better depends on the client — some thrive when code execution can combine basic tools, others do better with higher-level workflows. When in doubt, favour comprehensive coverage.

**Naming for discoverability.** Agents find tools by name, so names should be clear and descriptive, with consistent prefixes and action-oriented phrasing: `github_create_issue`, `github_list_repos`.

**Respecting the context window.** Concise tool descriptions, plus filtering and pagination on results, keep agents oriented. Design tools to return focused, relevant data. Where a client supports code execution, the agent can filter and process data itself, which helps further.

**Errors that teach.** An error message should point toward the fix, with concrete suggestions and next steps — not merely report failure.

### Read the protocol documentation

Begin with the sitemap at `https://modelcontextprotocol.io/sitemap.xml` to locate the relevant pages, then fetch individual pages with a `.md` suffix for markdown (for example `https://modelcontextprotocol.io/specification/draft.md`).

Prioritise:

- the specification overview and architecture;
- transport mechanisms — streamable HTTP and stdio;
- how tools, resources, and prompts are defined.

### Read the framework documentation

Recommended stack:

- **Language: TypeScript.** Its SDK support is strong and it runs comfortably in many execution environments (MCPB among them). Models also generate TypeScript well, thanks to its wide usage, static typing, and mature linting.
- **Transport:** streamable HTTP for remote servers, with stateless JSON — simpler to scale and maintain than stateful sessions with streaming responses. stdio for local servers.

Load the supporting material:

- **MCP Best Practices** — [the best-practices reference](./reference/mcp_best_practices.md), the core guidelines.
- **TypeScript:** fetch the SDK README from `https://raw.githubusercontent.com/modelcontextprotocol/typescript-sdk/main/README.md`, and use [the TypeScript guide](./reference/node_mcp_server.md) for patterns and examples.
- **Python:** fetch the SDK README from `https://raw.githubusercontent.com/modelcontextprotocol/python-sdk/main/README.md`, and use [the Python guide](./reference/python_mcp_server.md) for patterns and examples.

### Plan the implementation

Study the target service's API documentation: key endpoints, authentication requirements, data models. Use web search and fetching as needed. Then select tools, prioritising comprehensive coverage, and list the endpoints to implement starting with the most common operations.

## Phase 2 — Implement

### Project structure

Follow the language guide: [TypeScript](./reference/node_mcp_server.md) for project structure, `package.json`, and `tsconfig.json`; [Python](./reference/python_mcp_server.md) for module organisation and dependencies.

### Shared infrastructure first

Build the common utilities before individual tools:

- an API client that handles authentication;
- error-handling helpers;
- response formatting, in JSON and Markdown;
- pagination support.

### Then each tool

**Input schema**

- Zod in TypeScript, Pydantic in Python.
- Constraints stated, descriptions clear, examples included in field descriptions.

**Output schema**

- Declare `outputSchema` wherever the data is structured.
- Return `structuredContent` in tool responses (a TypeScript SDK feature) so clients can understand and process outputs reliably.

**Tool description**

- A concise summary of what it does, descriptions of its parameters, and the schema of what it returns.

**Implementation**

- Async/await for all I/O.
- Error handling that produces actionable messages.
- Pagination wherever results can grow.
- Both text content and structured data in responses, when using modern SDKs.

**Annotations** — set all four honestly:

- `readOnlyHint`
- `destructiveHint`
- `idempotentHint`
- `openWorldHint`

## Phase 3 — Review and test

Review the code for duplicated logic, consistent error handling, complete type coverage, and tool descriptions that are genuinely clear.

Then build and test:

- **TypeScript:** `npm run build` to verify compilation; exercise the server with the MCP Inspector via `npx @modelcontextprotocol/inspector`.
- **Python:** `python -m py_compile your_server.py` to verify syntax; test with the MCP Inspector.

The language guides carry the detailed testing approaches and quality checklists.

## Phase 4 — Evaluations

A finished server deserves evaluations that measure whether LLMs can actually use it. Load [the evaluation guide](./reference/evaluation.md) for the full method.

### What evaluations are for

They test whether a model, armed only with your server, can answer realistic and complex questions.

### Writing ten questions

1. **Inspect the tools** — list what exists and understand each capability.
2. **Explore the content** using READ-ONLY operations only.
3. **Generate ten questions** that are complex and realistic.
4. **Verify every answer** by solving each question yourself.

### What each question must be

- **Independent** — not dependent on any other question.
- **Read-only** — answerable with non-destructive operations alone.
- **Complex** — requiring multiple tool calls and genuine exploration.
- **Realistic** — grounded in use cases a human would care about.
- **Verifiable** — one clear answer, checkable by string comparison.
- **Stable** — the answer will not drift over time.

### Output format

An XML file shaped like this:

```xml
<evaluation>
  <qa_pair>
    <question>Find discussions about AI model launches with animal codenames. One model needed a specific safety designation that uses the format ASL-X. What number X was being determined for the model named after a spotted wild cat?</question>
    <answer>3</answer>
  </qa_pair>
<!-- More qa_pairs... -->
</evaluation>
```

## Reference library

Load these as the work demands.

**Core MCP documentation — load first**

- The protocol itself: start at `https://modelcontextprotocol.io/sitemap.xml`, then fetch pages with the `.md` suffix.
- [MCP Best Practices](./reference/mcp_best_practices.md) — universal guidelines covering server and tool naming, response formats (JSON versus Markdown), pagination, transport selection (streamable HTTP versus stdio), and security and error-handling standards.

**SDK documentation — load during Phases 1 and 2**

- Python: `https://raw.githubusercontent.com/modelcontextprotocol/python-sdk/main/README.md`
- TypeScript: `https://raw.githubusercontent.com/modelcontextprotocol/typescript-sdk/main/README.md`

**Language implementation guides — load during Phase 2**

- [Python implementation guide](./reference/python_mcp_server.md) — server initialisation patterns, Pydantic model examples, tool registration with `@mcp.tool`, complete working examples, and a quality checklist.
- [TypeScript implementation guide](./reference/node_mcp_server.md) — project structure, Zod schema patterns, tool registration with `server.registerTool`, complete working examples, and a quality checklist.

**Evaluation guide — load during Phase 4**

- [Evaluation guide](./reference/evaluation.md) — question-writing guidelines, answer-verification strategies, the XML format specification, example questions and answers, and how to run an evaluation with the provided scripts.
