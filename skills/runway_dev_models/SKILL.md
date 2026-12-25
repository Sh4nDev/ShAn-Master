---
name: runway-dev-models
description: "Use when adding or maintaining a direct Runway Dev model endpoint in an application, covering image, video, audio, and task handling. Discover current model access and constraints when needed, follow the exact endpoint contract, and integrate through the official SDK. For configured model-agnostic routing, use runway-dev-model-routers instead."
user-invocable: true
metadata:
  opencode/autoinvoke: true
---

# Direct Runway Dev Model Endpoints

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Wire a direct model endpoint into the application's existing server and user flow. When `runway-dev` is installed, consult it for account setup, credential boundaries, and the shared SDK guidance.

## Workflow

1. Inspect the app and find where users supply inputs and where outputs get consumed. Every Runway request stays behind the app's server boundary.
2. Respect a model the user or the existing app already chose explicitly. When a model still has to be selected, or current project access and constraints matter, ask Dev MCP's `list_models` for the relevant project and endpoint. Never guess a project ID, and never infer access from a model's name. When summarising the catalog, preserve each endpoint's returned price units and constraints, and check model counts against the full response.
3. Read the exact current endpoint reference, starting from `https://docs.dev.runwayml.com/llms.txt` and `https://docs.dev.runwayml.com/api.md`. Fields, allowed values, inputs, and outputs differ between models; never copy a schema from a neighbouring endpoint.
4. Use the official SDK for the app's language. For task-creating calls, chain `waitForTaskOutput()` or `wait_for_task_output()` from the unawaited `create()` response. Handle the documented task errors, and let the user inspect or recover a task rather than silently submitting it again.
5. Connect success, loading, and error states into the existing interface. Signed output URLs are temporary; persist the media if the application needs it later.
6. Validate locally as appropriate. A live generation costs money: run one only when requested or approved, and check the selected project's credit balance immediately beforehand.

## Inputs and credentials

Follow the current input documentation for HTTPS URLs, data URIs, and upload URIs. A file the user picks in the browser goes to the application's server first, then through the SDK's documented upload flow. Do not hand local filesystem paths to the API, and do not accept arbitrary client-supplied remote URLs without validation.

`RUNWAYML_API_SECRET` stays on the server, inside the project's existing secret mechanism. It never reaches browser code or MCP configuration; Dev MCP authenticates separately through OAuth.

## Current docs

- [Runway Dev agent context](https://docs.dev.runwayml.com/ai-context.md)
- [Models](https://docs.dev.runwayml.com/guides/models/)
- [Inputs](https://docs.dev.runwayml.com/assets/inputs/)
- [Outputs](https://docs.dev.runwayml.com/assets/outputs/)
- [SDK task waiting and errors](https://docs.dev.runwayml.com/api-details/sdks/)
