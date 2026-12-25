---
name: design-mobile-apps
description: Design mobile app screens in Sleek, edit existing Sleek projects, and build the resulting designs in React Native or HTML.
metadata:
  opencode/autoinvoke: true
  requires-env: SLEEK_API_KEY
---

# Mobile app design with Sleek

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

[![Design mobile apps in minutes](https://raw.githubusercontent.com/sleekdotdesign/agent-skills/main/assets/hero.png)](https://sleek.design)

## The service in brief

[sleek.design](https://sleek.design) exposes a REST API under `/api/v1/*` for creating
projects, designing screens from a brief, and fetching their HTML and renders.

- **Base URL**: `https://sleek.design`
- **Auth**: `Authorization: Bearer $SLEEK_API_KEY` — except the public device start/poll endpoints
- **Content-Type**: `application/json` for JSON bodies
- **CORS**: on for every `/api/v1/*` endpoint
- **Envelope**: judge by HTTP status first. Successful JSON wraps its payload in `data`,
  and lists add a sibling `pagination`. Errors carry top-level `code`, `status` and
  `message`, sometimes with `data.url`. Screenshots and share cards return image bytes on
  success; `204` has no body at all.
- **Ids**: opaque 11-character tokens such as `V1StGXR8Z5j`, no type prefix. An id alone
  doesn't say whether it names a project, screen, component, version or theme — track each
  one by the response field it arrived in.
- **Parsing**: save the body to a file (`curl -o run.json`) and parse the file. Piping JSON
  through `echo` mangles it: zsh turns the escaped `\\n` inside string values into real
  newlines and the body stops being valid JSON.
- **Docs**: OpenAPI spec at `https://sleek.design/api/v1/spec.json`, browsable docs at
  `https://sleek.design/api/v1/docs`. Pull the spec for any contract detail not covered here.

---

## Which direction are you going?

One run can do both — "design me a fitness app and build it in Expo" is a design pass and
then an implementation pass. Decide from the artefact in front of you, not from a single
reading of the request at the start:

**Designing** — you're about to send Sleek a chat message. Read [designing.md](designing.md)
first: the create → chat → screenshot loop, authoring a style direction, and when to seed
one from a reference instead.

**Implementing** — before writing code from a Sleek design, read
[implementing.md](implementing.md) for version selection, native conversion, working
features and acceptance checks.

## Two kinds of screenshot

- A **user shot** is the default render: viewport height, phone-shaped. This is what the
  user sees.
- A **review shot** sets `fullHeight: true`, one component per request. This is what you
  judge your own work against.

The companion files ask for one or the other by name.

---

## Getting an API key

No `SLEEK_API_KEY` set? Use the device flow so the raw key never passes through the user's
hands:

1. `POST https://sleek.design/api/v1/device/start` (no auth) with
   `{"source": "your-tool-slug"}`. Back come a `verificationUrl`, a human-checkable
   `userCode`, a secret `deviceCode`, and a poll `interval` in seconds.
2. Show the user the `verificationUrl` and `userCode`; they confirm the code matches
   before approving.
3. Poll `POST https://sleek.design/api/v1/device/poll` with `{"deviceCode": "..."}` every
   `interval` seconds. `pending` means keep waiting. On `approved`, store `data.key`
   privately as `SLEEK_API_KEY` immediately — it's handed over exactly once. On `expired`
   or `404 NOT_FOUND`, start a fresh flow. Response contract: [Device: Poll](endpoints.md#device-poll).

Fallback: **https://sleek.design/agents/setup** handles sign-in, plan upgrade and key
creation in one place; ask the user to paste the key back. Keys are also managed at
**https://sleek.design/dashboard/api-keys**. The full value shows only once, at creation,
and a free account holds one active key at a time.

**Plans**: free accounts get one-time trial credits (roughly one design run), enough to
see a first design before any payment decision; sustained use needs Pro or higher. No
figures live in this file on purpose — current price, billing periods and credit allowance
come from **https://sleek.design/agents.md**, generated from Sleek's live pricing, and get
quoted from there. When cost becomes relevant — the user asks, an upgrade is needed to
continue, or you're about to send them to a payment page — state the pricing plainly,
yearly option included, so the payment step never ambushes them.

---

## Endpoint map

| Method   | Path                                           | Scope             |
| -------- | ---------------------------------------------- | ----------------- |
| `GET`    | `/api/v1/projects`                             | `projects:read`   |
| `POST`   | `/api/v1/projects`                             | `projects:write`  |
| `GET`    | `/api/v1/projects/:id`                         | `projects:read`   |
| `DELETE` | `/api/v1/projects/:id`                         | `projects:write`  |
| `GET`    | `/api/v1/projects/:id/components`              | `components:read` |
| `GET`    | `/api/v1/projects/:id/components/:componentId` | `components:read` |
| `GET`    | `/api/v1/references`                           | any valid key     |
| `POST`   | `/api/v1/projects/:id/chat/messages`           | `chats:write`     |
| `GET`    | `/api/v1/projects/:id/chat/runs/:runId`        | `chats:read`      |
| `POST`   | `/api/v1/projects/:id/chat/runs/:runId/cancel` | `chats:write`     |
| `POST`   | `/api/v1/screenshots`                          | `screenshots`     |
| `POST`   | `/api/v1/share-cards`                          | `screenshots`     |
| `POST`   | `/api/v1/device/start`                         | public, no auth   |
| `POST`   | `/api/v1/device/poll`                          | public, no auth   |

Mint keys with only the scopes the task actually uses.

[endpoints.md](endpoints.md) specifies every row in full — request body, response shape,
field defaults, status codes. The table is enough to choose an endpoint; open the
reference for contract details it doesn't carry.

---

## Error shapes

```json
{
  "defined": true,
  "code": "FORBIDDEN",
  "status": 403,
  "message": "...",
  "data": { "url": "https://sleek.design/..." }
}
```

| HTTP | Code                    | When                                                                     |
| ---- | ----------------------- | ------------------------------------------------------------------------ |
| 401  | `UNAUTHORIZED`          | Missing/invalid/expired API key                                          |
| 403  | `FORBIDDEN`             | Valid key, wrong scope or plan                                           |
| 404  | `NOT_FOUND`             | Resource doesn't exist                                                   |
| 400  | `BAD_REQUEST`           | Validation failure                                                       |
| 409  | `CONFLICT`             | Another run is active for this project                                   |
| 429  | `TOO_MANY_REQUESTS`     | Render cap: 1000 screenshots + share cards per hour per org, counted on API-key requests only |
| 500  | `INTERNAL_SERVER_ERROR` | Server error                                                             |

`401`, `403` and `429` bodies may carry `data.url` — a page where the user can fix the
condition (create a key, upgrade the plan). Pass it through as-is.

Chat run-level errors arrive inside `data.error`:

| Code                              | Meaning                                                    |
| --------------------------------- | ---------------------------------------------------------- |
| `out_of_credits`                  | Organization has no credits left                           |
| `execution_failed`                | AI execution error                                         |
| `cancelled`                       | Run cancelled via the cancel endpoint                      |
| `request_message_persist_failed`  | The run failed before reaching the AI; the message was never stored |

For `out_of_credits`, relay `error.url` and wait for the user to resolve it. After either
recoverable failure, [Safe retries](designing.md#2-send-a-chat-message) says whether to
replay or make a new attempt.
