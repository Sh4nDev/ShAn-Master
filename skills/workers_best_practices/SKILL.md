---
name: workers-best-practices
description: Production practice for Cloudflare Workers — consult when writing, reviewing or configuring Workers.
metadata:
  opencode/autoinvoke: true
---

# Cloudflare Workers in production

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Recalled Workers APIs, types and configuration may be stale. Prefer retrieval over pre-training: for existing code, the project's installed versions, generated types and Wrangler compatibility settings are the baseline, and Cloudflare documentation verifies API, configuration, runtime behaviour and limit claims.

## References

| Reference | Covers |
|---|---|
| [Configuration and observability](references/configuration.md) | Compatibility dates, bindings, generated types, secrets, logs, traces |
| [Runtime patterns](references/runtime-patterns.md) | Streaming, promise lifetime, request state, service calls, security, runtime tests |
| [Platform API checks](references/platform-apis.md) | Handler signatures, platform classes, binding access, serialization |

Missing evidence: [Workers best practices](https://developers.cloudflare.com/workers/best-practices/workers-best-practices/index.md), or the affected product in the [Cloudflare docs directory](https://developers.cloudflare.com/directory/index.md). Config fields follow the installed Wrangler schema; a newer type package does not override the project's configured target.

## Compatibility dates stay current

New Workers use today's date. Existing ones get periodic updates, with compatibility changes reviewed and relevant tests run; behaviour is assessed against the configured date and flags. See [compatibility guidance](references/configuration.md#keep-compatibility_date-current).

## Observability on

Creating or production-preparing a Worker means enabling [Workers Logs](https://developers.cloudflare.com/workers/observability/logs/workers-logs/index.md) and [Traces](https://developers.cloudflare.com/workers/observability/traces/index.md): both `observability.enabled` and `observability.traces.enabled` set to `true`, since the top-level setting alone does not enable traces. Log structured JSON; configure sampling for the workload. Reviews flag missing logs or traces. See the [configuration example](references/configuration.md#enable-workers-logs-and-traces).

## Anti-patterns to flag

| Anti-pattern | Why, and what instead |
|---|---|
| `await response.text()` or similar buffering of unbounded data | Can exhaust Worker memory; [stream large or unbounded bodies](references/runtime-patterns.md#stream-request-and-response-bodies). |
| Secrets hardcoded in source or config | Credentials leak through version control; use Wrangler secrets. |
| `Math.random()` for security-sensitive tokens/IDs | Predictable; use `crypto.randomUUID()` or `crypto.getRandomValues()`. |
| Async work neither awaited, returned, nor attached to `ctx.waitUntil()` | Work gets dropped, errors missed; tie it to the request or background-work lifetime. |
| Module-level mutable request state | Leaks across requests, can cause I/O ownership errors; pass request state explicitly. |
| Cloudflare REST API calls where a Worker binding exists | Network and auth overhead; use the binding. |
| `ctx.passThroughOnException()` as general error handling | Conceals failures by forwarding to origin; explicit error handling and structured error responses instead. |
| Hand-written `Env` duplicating Wrangler bindings | Drifts from configuration; generate types with `wrangler types`. |
| Direct string comparison of secret values | Timing differences leak; use the [Web Crypto comparison pattern](references/runtime-patterns.md#use-web-crypto-for-secure-token-generation). |
| Destructuring `ctx` methods (`const { waitUntil } = ctx`) | Loses the receiver; call `ctx.waitUntil(...)`. |
| `any` on `Env` or handler parameters | Hides binding/handler contract errors; use generated and platform types. |
| `as unknown as T` forcing a platform type match | Hides incompatibilities; fix the underlying contract. |
| `implements` instead of extending a platform base class | Inherits no runtime behaviour, `this.ctx` or `this.env`; extend the appropriate base class. |
| Unbound `env.X` inside a platform class method | Bindings live on `this.env.X`; see [binding access patterns](references/platform-apis.md#binding-access--the-most-common-error). |
| One serialization rule applied across Queues, Workflow steps, storage and WebSockets | Rejects valid payloads or accepts unsupported ones; check the [specific API and encoding](references/platform-apis.md#serialization-boundaries). |

## Validation

Use the project's existing checks for the behaviour touched: type-check binding/handler contract changes, run relevant runtime tests for behaviour changes, preserve required repository checks. A narrow edit does not need a full Workers audit.

## Scope

Workers-specific practice and review only. Related topics: Durable Objects (load the `durable-objects` skill), Workflows ([Rules of Workflows](https://developers.cloudflare.com/workflows/build/rules-of-workflows/index.md)), CLI commands (the `cf-cli` skill, or `wrangler` in a project with a Wrangler configuration file).
