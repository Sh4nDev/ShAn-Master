---
name: building-python-mcp-servers
description: Build Python MCP (Model Context Protocol) servers with FastMCP that hold up in practice — tool design, error contracts, blocking work kept off the event loop, wrapping subprocesses and CLIs, single-file versus packaged distribution, testing without global state, and prompt-injection awareness. Use when writing an MCP server, exposing a tool or CLI to an LLM client, debugging tool registration or packaging, or testing MCP tools.
---

# Python MCP Servers That Hold Up

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

An MCP server puts tools in front of an LLM client — Claude Desktop, Claude Code, and their peers. Because the caller is a model rather than a programmer, the failure modes shift: errors have to be machine-readable, every input arrives untrusted, and a green test suite frequently proves nothing about whether the tools work. What follows are the patterns that keep recurring when these servers go wrong.

## A minimal FastMCP server

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("my-server")

@mcp.tool()
def read_config(path: str) -> dict:
    """Read a config file. `path` must be absolute."""
    p = Path(path)
    if not p.is_absolute():
        return {"error": "path must be absolute"}
    if not p.exists():
        return {"error": f"no such file: {path}"}
    return {"data": p.read_text()}

if __name__ == "__main__":
    mcp.run()
```

## Errors: return them, in one consistent shape

An uncaught exception reaches the model as an opaque protocol error it cannot reason about. Return a structured result in a predictable shape instead, and make callers check for it.

- **Choose a single error shape and never deviate.** A dict carrying an `"error"` key is the usual convention; document that callers must test for it.
- **Batch tools report what they skipped.** The classic inconsistency: a single-item tool collects per-item errors while its "run across a directory" sibling silently `continue`s past files that fail to load. To automation that is invisible data loss. Every batch tool returns its results *and* a per-item `skipped` or `errors` list.

```python
@mcp.tool()
def validate_dir(path: str) -> dict:
    results, skipped = {}, []
    for f in Path(path).glob("*.md"):
        try:
            results[f.name] = _validate(f)
        except Exception as e:
            skipped.append({"file": f.name, "error": str(e)})  # never silently continue
    return {"results": results, "skipped": skipped}
```

> A type trap worth knowing: YAML parses an unquoted ISO date (`date: 2025-06-15`) into a `datetime.date` — not a `str`, not a `datetime.datetime`. A validator handling only `str` and `datetime` will false-positive on native YAML dates. When validating parsed values, enumerate every type the parser can actually produce.

## Wrapping a subprocess or CLI

A large share of MCP servers shell out to another tool, and three failures repeat.

**1. Never throw stdout away on a non-zero exit.** Plenty of CLIs exit non-zero *by design* — a linter or mutation tester reporting findings — writing their real output to **stdout** while stderr stays empty. A wrapper that answers `f"Error: {result.stderr}"` whenever `returncode != 0` presents a successful run to the model as an empty `"Error: "`.

```python
def run_tool(args: list[str]) -> dict:
    r = subprocess.run(args, capture_output=True, text=True)
    return {                       # give the model BOTH streams and let it judge
        "returncode": r.returncode,
        "stdout": r.stdout,
        "stderr": r.stderr,
    }
```

**2. Match the version you actually wrap, and confirm subcommands exist.** A server written against a tool's 2.x CLI while the project pins 3.x will invoke subcommands and flags that no longer exist, breaking every wrapped tool at runtime. Read the *installed* version's `--help`, not your memory of it.

**3. Parse arguments safely.** `str.split()` mangles quoted arguments containing spaces; `shlex.split()` handles them. Never interpolate a client-supplied string into a shell command — pass an argv list to `subprocess.run`, with no `shell=True`. And when a tool accepts a target or path, remember the model — or content the model read — chose it. Validate it.

## Global state makes a server untestable

Parsing CLI arguments at import time into module globals (`WORKING_DIR`, `MAKEFILE_PATH`, caches, and so on) forces every test to `del sys.modules["server"]` and re-import under a patched `sys.argv` merely to reset state. That is brittle and easy to get wrong. Keep configuration in an object, pass it through, and build tools from a factory:

```python
def build_server(config: Config) -> FastMCP:
    mcp = FastMCP("my-server")

    @mcp.tool()
    def do_thing(x: str) -> dict:
        return {"result": _work(x, config)}   # config captured, not global

    return mcp
```

This also prevents **double registration**. A module-level "create all tools" loop *plus* the same loop inside `main()` registers everything twice when the file runs directly (`uv run server.py`, as Claude Desktop launches it) rather than through a console entry point. Register in exactly one place.

## Blocking work does not belong on the protocol loop

Do not assume the framework moves synchronous tool functions onto a worker thread; some FastMCP runtimes call them inline on the protocol event loop. A SQLite query, a filesystem walk, a dependency traversal, or a synchronous HTTP call taking five seconds then blocks pings and every unrelated request for those same five seconds.

Make the tool async and move only the blocking boundary into a thread:

```python
import asyncio

@mcp.tool()
async def find_dependents(item_id: int) -> dict:
    rows = await asyncio.to_thread(repository.find_dependents, item_id)
    return {"items": [row.to_dict() for row in rows]}
```

Mind connection ownership while doing so. A SQLite connection created on the event-loop thread must not be handed to the worker: open and close it inside `repository.find_dependents`, or use a pool or driver whose concurrency contract explicitly allows the handoff. Wrapping a shared, thread-affine connection in a thread merely trades event-loop starvation for intermittent database errors.

Test responsiveness, not just the slow tool's result. Start a deliberately blocked repository call, fire a lightweight tool (or a protocol ping) before releasing it, and require the lightweight request to finish first:

```python
slow = asyncio.create_task(call_tool("find_dependents", {"item_id": 42}))
await entered_worker.wait()

healthy = await asyncio.wait_for(call_tool("health", {}), timeout=0.2)
assert healthy == {"ok": True}

release_worker.set()
await slow
```

Timing the slow call alone cannot detect starvation. The regression to catch is independent protocol traffic ceasing to make progress.

## Sampling is optional — contain its failures inside the tool

A tool being called successfully does not guarantee `ctx.sample(...)` will work. The connected client may not support sampling at all, or its sampling handler may raise while processing the request. At the framework layer those are different failures; at the tool layer they are the same outcome: the requested analysis could not be produced.

Catch the exception at the sampling boundary **inside the tool** and convert it into the server's normal error shape. Relying on the framework's outer exception wrapper means the caller receives an opaque protocol or tool error instead of your documented contract.

```python
async def sample_or_error(ctx: Context, prompt: str) -> dict:
    try:
        response = await ctx.sample(prompt)
    except Exception as exc:
        return {"error": f"sampling failed: {exc}"}
    return {"result": response.text or ""}
```

Keep the `try` block narrow, so unrelated programming errors are not mislabelled as sampling failures. Test both boundaries explicitly — a client without sampling support, and a configured handler that raises — plus the empty-response case if the tool promises an empty string or another fallback.

## Distribution: single file versus package

Servers are often launched as one file (`uv run server.py`), which makes two packaging traps easy to ship unnoticed:

- **Name collision between module and package.** A top-level `server.py` beside a `server/` package directory means `import server` resolves to the package, shadowing the module. A console entry point such as `server:main` then finds no `main` and fails; only running the file directly works. Pick one name.
- **Build includes that are too narrow.** A configuration like `only-include = ["server.py"]` yields a wheel containing just that file, so `import server.analyzers` raises `ModuleNotFoundError` for anyone who `pip install`s it — even though `uv run server.py` works locally. Shipping a package means including the package and its data files.

For a PEP 723 single-file server, pin explicit versions in the inline `# /// script` header **and** keep them synchronised with `pyproject.toml`. A dependency that is imported but only present transitively breaks the moment the intermediary drops it.

## Testing that proves the tools work

Mock the subprocess or transport layer and assert that argv contains certain tokens, and you have locked in commands that may not exist in the wrapped tool. The suite stays green while every tool is broken at runtime; passing CI does **not** mean the server works.

- Keep at least one **integration test that runs the real wrapped tool** — or a real sample file — end to end.
- A bare `import server` smoke test proves nothing under a name collision, since it may import an empty package. Assert that a tool *runs and returns the expected output*.
- Test the error contract directly: malformed input returns your `"error"` shape, and batch tools populate `skipped`.

## All tool I/O is untrusted

Tool inputs, file contents, and above all **other tools' descriptions** can be attacker-influenced, and all of it flows into the model's context. A server feeding such text into a second LLM call is itself a prompt-injection surface; its output is advisory, never authoritative. Grant no tool more filesystem or network reach than it needs, validate paths, and never allow tool output to be treated as a trusted instruction.

## Checklist

```
Contract:
- [ ] One error shape everywhere; callers documented as checking it
- [ ] Batch tools return per-item skipped/errors (never a silent continue)
- [ ] Inputs validated before use (absolute paths, allowed types)
- [ ] Sampling failures — unsupported client and handler exception — normalised inside the tool

Subprocess:
- [ ] stdout and stderr both returned; non-zero exit not assumed to mean failure
- [ ] Pinned to the wrapped tool's real version; subcommands verified
- [ ] shlex.split for argument strings; argv list, no shell=True

Structure:
- [ ] No CLI parsing or global state at module level
- [ ] Tools registered in exactly one place
- [ ] Blocking database/filesystem/network work off the protocol event loop
- [ ] A concurrency test proves a lightweight request completes while a slow tool is blocked

Distribution and tests:
- [ ] No server.py / server/ collision; the build includes the whole package
- [ ] PEP 723 header dependencies pinned and in sync with pyproject
- [ ] An integration test exercises a real tool, not merely mocked argv
```

## How this maps onto the ffmpeg-skill repository

There, `mcp/server.py` is a hand-rolled stdio JSON-RPC server, not FastMCP, so the `@mcp.tool()` examples do not apply literally. Most of the *principles* transfer almost exactly, though, because that server's whole job is wrapping 42 subprocess-based CLI tools:

- The subprocess guidance — stdout/stderr handling, argv lists only, no `shell=True` — matches its actual design: `execution.shell: false` and `arbitrary_executables: false` are load-bearing guarantees in `contract --json`, not mere documentation.
- "No module-level global state" and "register in exactly one place" already hold by construction: `tools/list` is derived from `scripts/_contract.py` at call time rather than from a hand-written table (see `test_mcp_tools_match_contract` and `test_mcp_schema_drift_follows_the_scripts` in `tests/test_contract.py`).
- "Prove the tools actually work" is already the norm: `test_mcp_tool_call_round_trip` and the contract tests build real JSON-RPC requests and check real tool output, not mocked argv.
- The event-loop section does not apply: the server is synchronous stdio, not an async framework sharing one loop.
- The prompt-injection section deserves taking seriously as written: any tool whose input includes a caller-supplied path — nearly all of them — should be read with exactly that wariness.
