---
name: api-testing
description: >-
  Testing REST and GraphQL APIs through Playwright's APIRequestContext,
  Supertest, or a standalone HTTP client. Covers schema checks with
  Zod 4/AJV, auth flows, CRUD lifecycles, error and header assertions,
  pagination and timing budgets. Reach for it on: "API test," "endpoint
  test," "REST test," "GraphQL test," "schema validation," "Postman
  replacement," "retry after a timeout," "lost response," "duplicate
  order on retry." Not for consumer-driven contract verification (Pact,
  broker) — that is contract-testing — nor browser UI flows, which
  belong to playwright-automation. Related: contract-testing,
  test-data-management, ci-cd-integration, playwright-automation.
license: MIT
metadata:
  author: kindlmann
  version: "2.3"
  category: automation
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## What this catches

A field that quietly turns nullable, or vanishes, sails past
`toHaveProperty` spot-checks and then breaks the frontend in
production. Treating the schema as a contract moves that discovery
into CI. This skill builds REST and GraphQL tests that pin down
response shape, status codes, headers, auth boundaries and timing,
run against a real test environment rather than a mocked substitute.

## Questions to settle first

Look for `.agents/qa-project-context.md` before asking anything; if it
exists, take its answers and skip whatever it already settles. Then:

1. **REST, GraphQL, or both?** A REST-only suite needs plain HTTP
   assertions. GraphQL wants query/mutation builders and gains from an
   introspection-diff snapshot.
2. **How does auth work?** JWT, API key, OAuth 2.0 and session cookies
   each call for a different fixture strategy.
3. **Is there an OpenAPI/Swagger spec?** If so, generate Zod schemas
   from it as contracts (`orval`, `openapi-zod-client`) and consider
   fuzzing against the spec with Schemathesis.

## Principles

1. **Contracts, not internals.** Assert on shape, status and headers,
   not on private logic or database rows.
2. **Schema checks surface drift early.** A red schema test is a
   breaking change caught before your frontend finds it.
3. **Auth flows deserve tests too.** Login, logout, expiry and
   permission contracts all get exercised; refresh only where the app
   supports it. Clearing a client cookie proves nothing about whether
   the server revoked the session.
4. **Timing is assertable.** A performance regression caught in CI is
   far cheaper than one found in production.

## Exploring is not automating

Poking at an API by hand and testing it automatically are different
jobs; pick the tool that matches:

| Tool | Suits | Why |
|---|---|---|
| **Bruno** (v3.4+) | File-based collections, git-reviewable work, FOSS Postman replacement | Filesystem-first, no cloud sync needed; gRPC, OAuth and a GraphQL query builder included |
| **Hurl** (8.x) | Plain-text HTTP tests, CI smoke checks | Many requests plus assertions in one file; runs anywhere curl runs; certificate support and JSONPath (RFC 9535) queries |
| **Hoppscotch** | Postman-style exploration in the browser | Open source, quick checks without installing anything |
| **Playwright `APIRequestContext`** | Automated tests inside your runner | The focus of this skill, below |
| **Supertest** (Node) / **httpx** (Python) | In-process tests against your own app | Fastest feedback when you control both sides |

For new projects, skip Postman/Insomnia unless the team already has
real investment there. File-based tools like Bruno and Hurl review
cleanly in pull requests and do not rot the way drifting collections
do.

## Testing with Playwright

`APIRequestContext` runs API tests with no browser launched, and can
share cookie/storage state with browser contexts when needed. Use it
for:

- **Standalone API tests** — `request.get/post/...` with assertions on
  status, headers and body.
- **Browser and API together** — seed through the API, check the UI
  shows it, clean up through the API.
- **Authenticated fixtures** — log in once inside a fixture, hand tests
  a ready-authenticated `APIRequestContext`, dispose of it at teardown.
  Tokens are never hardcoded.

`references/playwright-setup.md` holds the `playwright.config.ts`,
standalone examples, a combined browser+API test and the authenticated
fixture.

## Validating shape with a schema

Check the whole response shape against a schema instead of sampling
fields with `toHaveProperty`. The usual options:

- **Zod 4** — define the schema, `safeParse` the response, assert
  `result.success`, and log `result.error.issues` when it fails so the
  diff is precise. Use the native Zod 4 string formats — `z.email()`,
  `z.uuid()`, `z.iso.datetime()` — since the chained
  `z.string().email()` forms are deprecated and headed for removal.
- **AJV with JSON Schema** — when JSON Schema already exists, say from
  an OpenAPI spec, compile and validate with `ajv` plus `ajv-formats`.
- **Neither available and new dependencies forbidden** — check by hand
  rather than skipping: assert the exact key set
  (`expect(Object.keys(body).sort()).toEqual([...])`) and every field's
  type, in one helper all tests reuse. An added, missing or retyped
  field still fails. State in the report that no schema library was
  available.

**Schema as contract:** API and tests import the same schema file, so
a shape change fails consumer tests immediately. With an OpenAPI spec,
generate that schema (`orval` or `openapi-zod-client`). Spec-first
teams can add **Schemathesis** as a CI job to fuzz the live API
against the spec, surfacing undocumented shapes and edge-case 500s.

`references/schema-validation.md` carries the Zod 4, AJV,
schema-as-contract and Schemathesis implementations.

## Patterns worth covering

Every endpoint gets a happy-path test and at least one error-path
test. The recurring shapes:

- **CRUD lifecycle** — a `describe.serial` block that creates, reads,
  updates, deletes, then confirms the 404, carrying the resource id
  between steps.
- **Auth flows** — successful login, bad credentials, expiry,
  logout/revocation, permission boundaries. Assert the documented
  status and body; a resource may deliberately return identical 404s
  for foreign and unknown IDs. Test refresh where the app implements
  it.
- **Error responses** — 400 for a malformed body, 422 for validation
  with field detail, 429 with `retry-after`. Happy-path-only suites do
  not ship.
- **Response headers** — `content-type`, `cache-control` and
  rate-limit headers asserted directly, never behind a conditional
  that might not fire. Pattern below.
- **Pagination** — first-page metadata, an out-of-range page coming
  back empty, invalid page sizes rejected.
- **Upload/download** — multipart upload plus `content-disposition`
  verification.
- **GraphQL** — a small `gql` helper, then query, mutation and
  invalid-query (errors array) cases, with an introspection-diff
  snapshot to catch fields removed in silence.
- **Webhooks** — stand up a throwaway HTTP server, register a webhook,
  trigger the event, assert delivery.

Runnable versions of all of these, performance assertions included,
live in `references/test-patterns.md`.

### Asserting headers

Headers are part of the contract: cache directives, rate-limit
information, content type, CORS policy. Read them with
`response.headers()`, index by lowercase name, and never hide the
assertion behind an `if (rateLimited)` that may never run.

```typescript
test('GET /api/users sets expected response headers', async ({ request }) => {
  const response = await request.get('/api/users');
  const headers = response.headers();

  expect(headers).toBeDefined();
  expect(headers['content-type']).toContain('application/json');
  expect(headers['cache-control']).toBeDefined();   // "no-store" | "max-age=60" | ...
});
```

Rate-limit and `retry-after` variants are in
`references/test-patterns.md` (Response Header Validation).

## Performance assertions

Response time and payload size can be asserted like anything else:
a hot endpoint answering inside a budget (500ms, say), payloads under
a size ceiling, a burst of concurrent requests absorbed without 5xx.
Code is in `references/test-patterns.md` (Performance Assertions).

## Evidence that actually distinguishes

An HTTP success, or a correct final state, can hide a wrong
intermediate step. Choose observations that separate the promised
effect from a plausible broken one:

- **Revocation:** capture a live session before logout, log out through
  the normal client, then replay the old credential from an
  independent context and assert the protected request is refused.
  Captured credentials stay out of reports and source control.
- **Persistence:** read or restart immediately after the operation
  under test, before a later write can persist state on its behalf.
  Check rollback before retry and successful recovery after it. Use
  real application/database state, with explicit test support where
  needed.
- **Calculated values:** start from independently known unit values
  and use more than one composition — one right total can conceal two
  errors cancelling out. Test boundary values that should pass as
  well as ones outside the allowed range.
- **Raw-body signatures:** sign the exact bytes sent. Include a valid
  but noncanonical JSON form, such as extra whitespace, plus a
  byte-tampered case that must be rejected. Parsing and reserialising
  before verification must not quietly redefine the signed message.
- **Idempotency:** after concurrent duplicates, and again after a
  restart, assert exactly one durable business effect. Try the same
  key with a changed payload. Identical status codes are not required;
  a repeated DELETE may return 204 then 404 if that is the contract.
- **Lost reply:** two answered requests sharing one key miss the case
  that duplicates orders in production — the write commits, the reply
  never arrives, the client retries. `references/lost-reply-retry.md`
  provides `retryAfterLostReply`, a proxy that drops the service's
  reply after the commit, lets the application's own client retry,
  and counts effects through an independent read. Add a restart where
  the project can restart the service. The same reference covers an
  MCP `tools/call`, where a retried call reruns the tool unless the
  server remembers the key. Report `one_effect` as one write surviving
  one lost reply, never as exactly-once delivery; `inconclusive`
  means nothing was actually lost and is not a pass.

When judging test quality, keep a healthy control and a deliberately
broken control for each critical assertion. A missed control is a
coverage gap to report, not a product failure.

## Anti-patterns

### 1. Hardcoded tokens
Tokens expire, rotate and differ per environment. Acquire them
dynamically through a login fixture.

### 2. Testing against production
These tests create, modify and delete data. Point them at a dedicated
test environment or a local instance.

### 3. Ignoring error responses
Happy-path-only suites never learn how rejection behaves. Exercise
each endpoint's documented error paths and assert no forbidden side
effect — without demanding every status code from every endpoint.

### 4. Conditional header assertions
Cache directives, rate limits, content type and CORS live in headers.
Assert them directly on every relevant response; a check inside
`if (rateLimited)` may never execute and proves nothing.

### 5. Leaving test data behind
Resources created and never deleted pollute the database. Clean up in
`afterEach`/`afterAll` hooks or fixture teardown.

### 6. Treating API tests as unit tests
Do not mock the database; these tests verify the contract from the
consumer's side. Mock only genuine third parties you do not own, like
payment gateways or external SaaS.

### 7. Skipping idempotency
Repeated PUT and DELETE should preserve the intended state; check
state and side effects against each endpoint's documented contract per
attempt. For a POST carrying an idempotency key, also test the retry
after a lost reply (`references/lost-reply-retry.md`) through the
client that retries in production.

## Done when

- Every target endpoint has a happy-path test and at least one
  error-path test with the 4xx/5xx response validated.
- Every clause of the API contract has a test or an explicit
  "not covered" line in the report — including clauses no loaded skill
  covers, such as access rules on admin, debug and test-only routes,
  stated latency budgets and health endpoints. A suite shaped only by
  the skills you loaded skips the clauses between them.
- Supported auth flows exercised: successful login, invalid
  credentials, expiry, logout/revocation and the documented permission
  boundary, plus refresh where implemented.
- Response shape validated by schema (Zod 4 or AJV, or an exact
  key-set and field-type check where neither may be installed), not
  `toHaveProperty` spot-checks.
- Header assertions covering at least `content-type` and any
  cache/rate-limit headers the API sets, asserted unconditionally.
- Contract tests wherever another team or service consumes the
  endpoint (shared schema file; consumer-driven verification belongs
  to `contract-testing`).
- Real third-party calls (payment gateways, external SaaS) mocked or
  virtualised, while the API and its database run for real.
- The CI job for the suite exits 0 against the test environment.

## Reference files (in `references/`)

- **playwright-setup.md** — `playwright.config.ts`, standalone API
  tests, combined browser+API tests, authenticated
  `APIRequestContext` fixture.
- **schema-validation.md** — Zod 4 and AJV/JSON-Schema validation, the
  schema-as-contract pattern, Schemathesis spec-driven fuzzing.
- **lost-reply-retry.md** — `startReplyDroppingProxy` and
  `retryAfterLostReply`: drop the reply to a committed write, retry
  through the real client (optionally across a restart), count the
  business effects, and what `one_effect` does and does not prove.
  Applies to REST writes, webhook receivers and MCP `tools/call` over
  HTTP.
- **test-patterns.md** — runnable CRUD lifecycle, auth flows, error
  responses, response headers, pagination, file upload/download,
  GraphQL with introspection diff, webhook and performance tests.

## Related skills

- **contract-testing** — consumer-driven verification with Pact/broker,
  for when a separate team consumes your API and compatibility must be
  guaranteed, not just schema-shared.
- **playwright-automation** — browser E2E testing, Page Object Model,
  combined browser + API patterns.
- **ci-cd-integration** — running API suites in CI, parallelisation,
  environment management.
- **test-strategy** — deciding what belongs at the API layer versus
  unit or E2E.
