---
name: use-ai-sdk
description: 'Help with Vercel''s AI SDK: generateText, streamText, ToolLoopAgent, embed, tool calling, structured output, providers, agents, chatbots, RAG, and React hooks such as useChat or useCompletion. Reach for it on "AI SDK", "add AI to my app", "build an agent" and similar requests.'
metadata:
  opencode/autoinvoke: true
---

## What you are working with

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Vercel's AI SDK ships as the `ai` npm package. It gives one TypeScript surface across many model providers covering text generation, structured output, tools, agents, embeddings and framework UI bindings.

- Repo: https://github.com/vercel/ai
- Docs: https://ai-sdk.dev/docs

## Memory is the enemy here

This SDK moves fast. Function names, options and model identifiers from training data are frequently renamed, removed or retired, and the UI hooks (`useChat` above all) change more than most. Treat anything recalled rather than checked as suspect.

Rule: do not write SDK code from recollection. Confirm each API, option and pattern against documentation matching the version actually installed.

## Trust the docs inside node_modules

The installed package carries its own docs and source, so they always agree with the code on disk:

1. Confirm `ai` exists — look in `node_modules/ai/`, or in a monorepo workspace package such as `apps/<name>/node_modules/ai/`. Missing everywhere? Install just `ai` into the target package with the project's manager (`pnpm add ai --filter <pkg>`, `npm install ai`, etc.). Provider packages (`@ai-sdk/openai`) and framework packages (`@ai-sdk/react`) come later, only when the task needs them.
2. Search `node_modules/ai/docs/` and `node_modules/ai/src/` (adjusting for the workspace path).
3. Provider/framework packages bundle docs the same way, under `node_modules/@ai-sdk/<name>/docs/`.
4. Gaps can be filled at https://ai-sdk.dev/docs — appending `.md` to a page URL returns markdown, and `https://ai-sdk.dev/api/search-docs?q=your_query` searches.
5. If neither docs nor source support an answer, say that plainly instead of guessing.

## Quickest start: AI Gateway

The gateway fronts OpenAI, Anthropic, Google and others behind one API, so you skip per-provider packages and multiple keys:

1. Authenticate via OIDC on Vercel deployments, or obtain a gateway API key.
2. Expose it as `AI_GATEWAY_API_KEY`.
3. Name models as `provider/model` strings.

Follow the bundled guide and gateway docs for exact setup.

### Picking a model

Never reuse a remembered model ID. Pull the live catalogue first, without truncating it (no `head`), so the newest entries stay visible:

```bash
# Every available model
curl -s https://ai-gateway.vercel.sh/v1/models | jq -r '.data[].id'

# One provider only (anthropic, openai, google, ...)
curl -s https://ai-gateway.vercel.sh/v1/models | jq -r '[.data[] | select(.id | startswith("anthropic/")) | .id] | reverse | .[]'
```

Among versions of the same model, take the highest version number.

## Agents

Prefer the SDK's own agent abstraction (for example `ToolLoopAgent`) over a hand-written tool loop. On the client, derive the UI message type from the agent definition so `useChat` stays end-to-end typed. Consumption differs per framework: detect the stack from `package.json`, then follow that framework's quickstart. Current agent/tool/type-safety APIs live in the bundled docs' agents section or at https://ai-sdk.dev/docs.

## DevTools

The separate DevTools package records requests, responses, tool calls, token usage and multi-step runs for inspection while developing. Local development only; setup is in its bundled docs.

## Stay current

Stale installs cause most failures. Compare:

- Installed: `version` in `node_modules/ai/package.json`.
- Latest: `npm view ai version`.

A full major version (or more) behind means warn the user and recommend upgrading first; migration guides are at https://ai-sdk.dev/docs/migration-guides.

## After editing

Run the project's type checker. Set only options that differ from defaults, checking docs/source for those defaults rather than spelling everything out. When type errors appear, they usually trace back to a remembered, since-changed API — go back to the current docs.
