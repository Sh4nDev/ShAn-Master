---
name: elevenlabs-agents
description: Build voice AI agents with ElevenLabs — voice assistants, customer-service bots, interactive voice characters, any real-time voice conversation — and configure an agent's tools, workflows and procedures, including creating, editing and publishing free-form and structured procedure drafts on an agent branch through the SDKs or REST API.
license: MIT
compatibility: Requires internet access and an ElevenLabs API key (ELEVENLABS_API_KEY).
metadata:
  opencode/autoinvoke: true
---

# ElevenLabs Agents Platform

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Voice AI agents with natural conversation, several LLM providers, custom tools and easy web embedding.

> **Setup before writing code:** if this project has no `ELEVENLABS_API_KEY`, run `npx -y @elevenlabs/cli@latest onboard init` from the app's folder and follow its output — it signs the user in and stores a project key, so nobody copies one by hand. Otherwise see the [Installation Guide](references/installation.md) for CLI and SDK setup.

## Quick start with the CLI

The CLI is the recommended route for creating and managing agents:

```bash
# Install CLI and authenticate
npm install -g @elevenlabs/cli
elevenlabs auth login

# Initialize project and create an agent
elevenlabs agents init
elevenlabs agents add "My Assistant" --template complete

# Push to ElevenLabs platform
elevenlabs agents push
```

**Templates available:** `complete`, `minimal`, `voice-only`, `text-only`, `customer-service`, `assistant`.

### Python

```python
from elevenlabs import ElevenLabs

client = ElevenLabs()

agent = client.conversational_ai.agents.create(
    name="My Assistant",
    conversation_config={
        "agent": {
            "first_message": "Hello! How can I help?",
            "language": "en",
            "prompt": {
                "prompt": "You are a helpful assistant. Be concise and friendly.",
                "llm": "gemini-2.0-flash",
                "temperature": 0.7
            }
        },
        "tts": {"voice_id": "JBFqnCBsd6RMkjVDRZzb"}
    }
)
```

### JavaScript

```javascript
import { ElevenLabsClient } from "@elevenlabs/elevenlabs-js";
const client = new ElevenLabsClient();

const agent = await client.conversationalAi.agents.create({
  name: "My Assistant",
  conversationConfig: {
    agent: {
      firstMessage: "Hello! How can I help?",
      language: "en",
      prompt: {
        prompt: "You are a helpful assistant.",
        llm: "gemini-2.0-flash",
        temperature: 0.7
      }
    },
    tts: { voiceId: "JBFqnCBsd6RMkjVDRZzb" }
  }
});
```

### CLI

The CLI reads `ELEVENLABS_API_KEY` from the environment on its own:

```bash
elevenlabs agents create \
  --json '{"name": "My Assistant", "conversation_config": {"agent": {"first_message": "Hello!", "language": "en", "prompt": {"prompt": "You are helpful.", "llm": "gemini-2.0-flash"}}, "tts": {"voice_id": "JBFqnCBsd6RMkjVDRZzb"}}}'
```

## Starting conversations

**Authenticated WebRTC:** request a session token from your backend; the response carries both token and conversation ID.

```python
session = client.conversational_ai.conversations.get_webrtc_token(
    agent_id="your-agent-id",
)
print(session.token, session.conversation_id)
```

**Server-side (Python):** a signed URL for the client to connect with.

```python
signed_url = client.conversational_ai.conversations.get_signed_url(
    agent_id="your-agent-id",
    environment="staging",
)
```

**Client-side (JavaScript):**

```javascript
import { Conversation } from "@elevenlabs/client";

const conversation = await Conversation.startSession({
  agentId: "your-agent-id",
  environment: "staging",
  overrides: { asr: { keywords: ["ElevenLabs", "TechCorp"] } },
  onMessage: (msg) => console.log("Agent:", msg.message),
  onUserTranscript: (t) => console.log("User:", t.message),
  onPing: (event) => console.log("Estimated latency:", event.ping_ms),
  onContextUsage: ({ model, context_tokens, context_limit_tokens }) =>
    console.log(`${model}: ${context_tokens}/${context_limit_tokens} context tokens`),
  onError: (e) => console.error(e)
});
```

**React hook:** wrap hook consumers in `ConversationProvider`. Prefer the granular hooks — `useConversationControls`, `useConversationStatus` — for session controls and UI state; `useConversation` remains as the all-in-one convenience hook. Provider-level callbacks such as `onError` let React handle conversation errors in one place.

```typescript
import {
  ConversationProvider,
  useConversationControls,
  useConversationStatus,
} from "@elevenlabs/react";

function Agent({ signedUrl }: { signedUrl: string }) {
  const { startSession, endSession } = useConversationControls();
  const { status } = useConversationStatus();

  if (status === "connected") {
    return <button onClick={endSession}>End conversation</button>;
  }

  return (
    <button onClick={() => startSession({ signedUrl })}>
      Start conversation
    </button>
  );
}

function App({ signedUrl }: { signedUrl: string }) {
  return (
    <ConversationProvider
      onError={(error) => console.error("Conversation error:", error)}
      onPing={(event) => console.log("Estimated latency:", event.ping_ms)}
      onContextUsage={({ model, context_tokens, context_limit_tokens }) =>
        console.log(`${model}: ${context_tokens}/${context_limit_tokens} context tokens`)
      }
    >
      <Agent signedUrl={signedUrl} />
    </ConversationProvider>
  );
}
```

## Configuration

| Provider | Models |
|----------|--------|
| OpenAI | `gpt-6.1-sol`, `gpt-6-sol`, `gpt-6-luna`, `gpt-6-astra`, `gpt-5.6-sol`, `gpt-5.6-terra`, `gpt-5.6-luna`, `gpt-5.5`, `gpt-5.5-2026-04-23`, `gpt-5.4`, `gpt-5.4-mini`, `gpt-5.4-nano`, `gpt-5.4-2026-03-05`, `gpt-5.4-mini-2026-03-17`, `gpt-5.4-nano-2026-03-17`, `gpt-5`, `gpt-5-mini`, `gpt-5-nano`, `gpt-4.1`, `gpt-4.1-mini`, `gpt-4.1-nano`, `gpt-4o`, `gpt-4o-mini`, `gpt-4-turbo` |
| Anthropic | `claude-opus-5-5`, `claude-opus-5`, `claude-sonnet-5-5`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-sonnet-4-6`, `claude-sonnet-4-5`, `claude-sonnet-4`, `claude-haiku-4-5`, `claude-3-7-sonnet`, `claude-3-5-sonnet`, `claude-3-haiku` |
| Google | `gemini-4-argon`, `gemini-3.8-flash`, `gemini-3.7-flash`, `gemini-3.6-flash`, `gemini-3.1-flash-lite-preview`, `gemini-3.1-pro-preview`, `gemini-3-pro-preview`, `gemini-3-flash-preview`, `gemini-2.5-flash`, `gemini-2.5-flash-lite`, `gemini-2.0-flash`, `gemini-2.0-flash-lite` |
| ElevenLabs | `glm-52`, `deepseek-v41-flash`, `glm-45-air-fp8`, `qwen3-30b-a3b`, `qwen36-35b-a3b`, `qwen35-35b-a3b`, `qwen35-397b-a17b`, `nemotron-35-super-vl-nvfp4`, `gpt-oss-120b` |
| Custom | `custom-llm` (bring your own endpoint) |
|------|------------|
|-------------|----------|
|------|-----|---------|
|-----------|------|
|------|---------|

`GET /v1/convai/llm/list` shows the current model catalog, including deprecation state, token and context limits, capability flags such as image-input support, and model-specific reasoning-effort support.

Running an agent on an ElevenLabs Realtime model instead of separate LLM and TTS models (`conversation_config.realtime_model`) is covered by the `realtime` skill.

**Popular voices:** `JBFqnCBsd6RMkjVDRZzb` (George), `EXAVITQu4vr4xnSDxMaL` (Sarah), `onwK4e9ZLuTAKqWW03F9` (Daniel), `XB0fDUnXU5powFXDhCwa` (Charlotte).

**Turn eagerness:** `patient` (waits longer for the user to finish), `normal`, or `eager` (responds quickly).

All options are in [Agent Configuration](references/agent-configuration.md).

## Structuring the system prompt

Section the prompt with markdown headings; the model prioritises and interprets instructions more reliably that way ([prompting guide](https://elevenlabs.io/docs/eleven-agents/best-practices/prompting-guide)):

```
# Personality   – named character, 2-3 traits
# Environment   – where they work, who they talk to
# Tone          – vocal style as 4-5 bullets
# Goal          – what success looks like (numbered for multi-step flows)
```

Instructions stay short and action-based. Mark critical steps with "This step is important." For critical refusal or safety rules, put concise instructions in the prompt and also configure independent custom Guardrails through `platform_settings.guardrails` (see [Guardrails](#guardrails)).

## Tools

Agents extend through webhook, client and built-in system tools, defined inside `conversation_config.agent.prompt`. Workspace environment variables can resolve per-environment server tool URLs, headers and auth connections, and runtime system variables such as `{{system__conversation_history}}` can pass full conversation context into tool calls where needed.

```python
"prompt": {
    "prompt": "You are a helpful assistant that can check the weather.",
    "llm": "gemini-2.0-flash",
    "tools": [
        # Webhook: server-side API call
        {"type": "webhook", "name": "get_weather", "description": "Get weather",
         "api_schema": {"url": "https://api.example.com/weather", "method": "POST",
             "request_body_schema": {"type": "object", "properties": {"location": {"type": "string"}}, "required": ["location"]}}},
        # Client: runs in the browser
        {"type": "client", "name": "show_product", "description": "Display a product",
         "parameters": {"type": "object", "properties": {"productId": {"type": "string"}}, "required": ["productId"]}}
    ],
    "built_in_tools": {
        "end_call": {},
        "transfer_to_number": {"transfers": [{"transfer_destination": {"type": "phone", "phone_number": "+1234567890"}, "condition": "User asks for human support"}]}
    }
}
```

**Client tools** run in the browser:

```javascript
clientTools: {
  show_product: async ({ productId }) => {
    document.getElementById("product").src = `/products/${productId}`;
    return { success: true };
  }
}
```

Complete documentation: [Client Tools Reference](references/client-tools.md).

### Built-in system tools

Configured under `conversation_config.agent.prompt.built_in_tools`. `{}` enables defaults, a `description` customises, omission disables.

| Tool | Enable for |
|------|------------|
| `end_call` | All agents |
| `language_detection` | Multilingual agents |
| `transfer_to_number` | Phone-based human escalation |
| `transfer_to_agent` | Multi-agent workflows |
| `skip_turn` | Tutoring / coaching (silent listening) |
| `voicemail_detection` | Outbound calling |
| `play_keypad_touch_tone` | IVR navigation |

`start_procedure` and `end_procedure` are not configured here; the platform adds them automatically once an agent has at least one procedure (see [Procedures](#procedures)).

`run_subagent` delegates a task to another configured agent. Add it to `conversation_config.agent.prompt.tools` with `params.system_tool_type: "run_subagent"` and an `agents` array; each entry requires `agent_id` and `description`, with `branch_id` and a JSON-schema `parameters` object optional.

`knowledge_base` lets the model choose how to inspect attached knowledge. Add it to `conversation_config.agent.prompt.tools` with `type: "system"`, a `name`, and `params.system_tool_type: "knowledge_base"`, exposing any combination of `cat`, `keyword`, `semantic` and `ls` through `enabled_strategies`:

```json
{
  "type": "system",
  "name": "knowledge_base",
  "description": "Search the attached knowledge base.",
  "params": {
    "system_tool_type": "knowledge_base",
    "enabled_strategies": ["semantic", "keyword"]
  }
}
```

### Integration tools

Pre-built, platform-managed connectors. Create a connection with credentials, then attach through `tool_ids`:

| Integration | Use case |
|-------------|----------|
| `calcom` | Scheduling appointments |
| `salesforce` | CRM lookups, case creation |
| `hubspot` | CRM, marketing, contacts |
| `zendesk` | Support ticketing |

The flow runs in three steps: `POST /v1/convai/api-integrations/{id}/connections`, then `GET /v1/convai/api-integrations/{id}/tools`, then `POST /v1/convai/tools` with `api_integration_id` and `api_integration_connection_id`. Attach to the agent with `"prompt": {"tool_ids": ["tool_xxxx"]}`. Inline `tools` and `tool_ids` coexist — prefer an integration over duplicating it as a custom webhook.

### Public-API webhook examples

No-auth APIs handy for prototypes (URLs must be HTTPS):

| Tool | URL | Purpose |
|------|-----|---------|
| `get_weather` | `https://wttr.in/{location}?format=j1` | Current weather |
| `search_wikipedia` | `https://en.wikipedia.org/api/rest_v1/page/summary/{topic}` | Topic summary |
| `get_exchange_rate` | `https://open.er-api.com/v6/latest/{base_currency}` | FX rates |

## Workflows

Conversations can route through discrete steps with branching logic, defined under the agent's top-level `workflow` field. Reference: [Agent Workflows](https://elevenlabs.io/docs/eleven-agents/customization/agent-workflows).

**Node types:** `start` (ID must be `"start_node"`), `end` (`outcome` records the conversation as `success`, the default, or `failure`), `override_agent` (a subagent step with `label` and `additional_prompt`), `dispatch_tool` (runs a tool with success/failure routing), `agent_transfer`, `transfer_to_number`.

**Edge types:** `unconditional`, `llm` (a natural-language condition), `expression` (a deterministic data check). Tool nodes carry separate success and failure edges.

**Scope tools per step** with `additional_tool_ids` on a node, so the wrong tool cannot fire at the wrong step. Conversational routing nodes such as greeting and `classify_intent` get `additional_tool_ids: []`, leaving them to converse only:

```json
{
  "type": "override_agent",
  "label": "Book Appointment",
  "additional_prompt": "Discuss preferred dates and doctors. Show the booking form once agreed.",
  "entry_behavior": "wait_for_user",
  "additional_tool_ids": ["show_booking_form", "display_appointment_card"],
  "position": {"x": 0, "y": 400}
}
```

Every node needs a `position` (`{x, y}`) so the editor renders cleanly: start at `y=0`, `end` at the bottom, branches spaced horizontally at `x=-150` and `x=150`, with suggested spacing of 200px vertically between levels and 300px horizontally between branches. Keep workflows to 4–7 nodes and always leave a path to `end`.

`entry_behavior` on `override_agent` nodes decides whether a sub-agent speaks immediately (`generate_immediately`), waits for user input (`wait_for_user`), or leaves it to the platform (`auto`).

For nested agent transfers, set `enable_nesting` on a `standalone_agent` node and `return_when_nested` on an `end` node that should hand control back to the parent workflow.

## Procedures

Reusable instruction blocks the agent runs when a trigger matches. A procedure is `free_form` — markdown guidance the agent adapts, and the only type able to reference knowledge base documents — or `deterministic`, called "structured" in the dashboard: typed steps in a fixed order, for flows that must run identically every time. The full CLI and SDK flow is in [Using the Procedure API](references/using-procedure-api.md); the step reference, validation rules and authoring guidance in [Writing Procedures](references/writing-procedures.md).

Procedures live on an agent branch, and every write stages a per-user draft:

| Operation | Call |
|-----------|------|
| List, create, read, update, discard, remove | `/v1/convai/agents/{agent_id}/branches/{branch_id}/procedures...` (`procedures.*` and `procedures.drafts.*` in the SDKs) |
| Publish | `PATCH /v1/convai/agents/{agent_id}?branch_id=...` (`agents.update`) |

Semantics worth knowing before writing any of these calls:

- Nothing reaches the live agent until publishing, and publishing is not a procedure endpoint: one PATCH on the agent versions every changed procedure draft on the branch.
- `GET .../procedures/{procedure_id}` reads branch HEAD and returns `404` until that procedure's first publish. Read the `/draft` variant to see a procedure just created; do not retry the create.
- Turning a structured procedure's steps into the form the agent executes is compiling. The platform compiles every structured procedure when the agent draft is saved or the agent published; authors never compile anything. The compiled result currently shows as read-only nodes in the dashboard's Workflow tab. Both draft save and publish validate every structured procedure on the branch, and a failed operation writes nothing. To validate without publishing, save an agent draft with `POST /v1/convai/agents/{agent_id}/drafts?branch_id=...`, sending the agent's current `name`, `conversation_config`, `platform_settings` and `workflow` unchanged, then discard that draft with `DELETE` on the same path — see [Using the Procedure API](references/using-procedure-api.md#validate-without-publishing).
- An invalid structured procedure makes publish or draft save return `400` with `status` `procedure_validation_failed` and `errors` keyed by procedure ID, each entry carrying the offending field's `path` and a message. Nothing is written; repair the draft and publish again.
- A draft update replaces the whole body: read the draft first, then resend `name`, `type` and `trigger` alongside the new `content`. `type` cannot change after creation.
- `content` is markdown for `free_form`, and a JSON-encoded object with a `steps` array for `deterministic`. The trigger is the top-level `trigger` field in both cases, never part of `content`. Serialise it; do not hand-escape quotes.
- A third `type`, `folder`, groups procedures in the dashboard. Folders carry no `content` or `trigger`; move a procedure into one with `POST .../procedures/{procedure_id}/move`.
- The agent keeps the five most recently started procedures in context. Beyond that, the content, inline tools and knowledge base documents of the oldest free-form ones drop out of the prompt, though the procedures stay active. Keep procedures focused and use sub-procedures so few are active at once.
- Routing follows the `trigger` text, not the procedure name. Write concrete, non-overlapping triggers covering the phrasings a user would actually say; the model sees only a numbered menu of triggers, never names or IDs.
- To restrict the starting agent to selected procedures for one conversation, enable `platform_settings.overrides.enable_procedure_ids_from_client`, then pass their IDs as `procedure_ids` in conversation initiation data. An empty list disables all procedures for that starting agent.
- Procedure APIs need `elevenlabs` (Python) or `@elevenlabs/elevenlabs-js` at `2.60.0` or newer.

## Guardrails

Layered safety enforcement running independently of the LLM, configured under `platform_settings.guardrails` rather than in the system prompt. Reference: [Guardrails](https://elevenlabs.io/docs/eleven-agents/best-practices/guardrails).

```json
"platform_settings": {
  "guardrails": {
    "version": "1",
    "focus": {"is_enabled": true},
    "prompt_injection": {"is_enabled": true},
    "content": {"config": {"harassment": {"is_enabled": true, "threshold": 0.5}}},
    "custom": {
      "config": {
        "configs": [{
          "is_enabled": true,
          "name": "No medical diagnoses",
          "prompt": "Block the agent from providing medical diagnoses or treatment advice.",
          "execution_mode": "blocking",
          "model": "gemini-2.5-flash-lite",
          "history_message_count": 1,
          "trigger_action": {"type": "retry", "feedback": "Reason: {{trigger_reason}}"}
        }]
      }
    }
  }
}
```

**Types:** `focus` (on-topic), `prompt_injection` (manipulation defence), `content` (category filters), `custom` (LLM-evaluated domain rules). Content categories include `harassment`, `profanity`, `sexual`, `violence`, `self_harm` and `medical_and_legal_information`, with thresholds from `0.0` to `1.0` (default `0.3`). Custom rules use `execution_mode: "blocking"` with a `model`, `history_message_count` and `trigger_action` (for example `retry` with feedback); they evaluate in parallel and fail open.

**By vertical:** healthcare, finance and legal enable `medical_and_legal_information`; education and youth enable `sexual`, `violence`, `self_harm`, `profanity`; support and sales enable `harassment` and `profanity`. Every agent benefits from `focus` plus `prompt_injection` plus 2–4 custom rules.

## Testing agents

Three test types, created through `POST /v1/convai/agent-testing/create` and attached with a PATCH on the agent. Reference: [Agent Testing](https://elevenlabs.io/docs/eleven-agents/customization/agent-testing).

| Type | Purpose |
|------|---------|
| `llm` | Scenario test — does the agent respond appropriately to a message? |
| `tool` | Tool-call test — right tool, right parameters? |
| `simulation` | Multi-turn flow with a simulated user persona |

```json
// Tool-call test (snake_case throughout; chat_history role is "user" or "agent")
{
  "name": "Books with correct doctor and date",
  "type": "tool",
  "chat_history": [
    {"role": "user", "message": "Dr. Smith on March 5 at 2pm", "time_in_call_secs": 10}
  ],
  "tool_call_parameters": {
    "referenced_tool": {"id": "show_booking_form", "type": "client"},
    "parameters": [
      {"path": "doctor_name", "eval": {"type": "llm", "description": "Should reference Dr. Smith"}},
      {"path": "date", "eval": {"type": "regex", "pattern": "2025-03-05|March 5"}}
    ]
  }
}
```

Eval strategies: `exact`, `regex`, `llm`. Prompt evaluation criteria support binary scoring, or numeric scoring with `scoring_mode: "numeric_uniform"`, `max_score` and `score_instructions`; numeric scores are normalised into the aggregate conversation success percentage. Attach through an agent update:

```bash
elevenlabs agents update --agent-id "your-agent-id" \
  --json '{"platform_settings": {"testing": {"attached_tests": [{"test_id": "test_xxxx"}]}}}'
```

Selected tests run through `POST /v1/convai/agents/{agent_id}/run-tests`; the body requires `tests` and accepts `repeat_count` from `1` to `50`. Simulation tests may define up to 30 `success_conditions` prompts, all evaluated and merged into the final result, and `tool_mock_overrides` keyed by tool ID to replace shared response mocks for one test — each override an array of mocks with a required `mock_result`, `is_error: true` exercising a tool-failure path. Overrides apply only to tools enabled for mocking through `tool_mock_config`. For a completed conversation, one evaluation criterion reruns through `POST /v1/convai/conversations/{conversation_id}/analysis/evaluations/run` with `evaluation_id` in the body.

## Widget embedding

```html
<elevenlabs-convai agent-id="your-agent-id"></elevenlabs-convai>
<script src="https://unpkg.com/@elevenlabs/convai-widget-embed" async type="text/javascript"></script>
```

Customise with attributes: `avatar-image-url`, `action-text`, `start-call-text`, `end-call-text`. All options: [Widget Embedding Reference](references/widget-embedding.md).

## Outbound calls

Agents can place outbound phone calls through Twilio or Exotel; the examples use Twilio, and the reference covers Exotel.

### Python

```python
response = client.conversational_ai.twilio.outbound_call(
    agent_id="your-agent-id",
    agent_phone_number_id="your-phone-number-id",
    to_number="+1234567890",
    call_recording_enabled=True
)
print(f"Call initiated: {response.conversation_id}")
```

### JavaScript

```javascript
const response = await client.conversationalAi.twilio.outboundCall({
  agentId: "your-agent-id",
  agentPhoneNumberId: "your-phone-number-id",
  toNumber: "+1234567890",
  callRecordingEnabled: true,
});
```

### CLI

```bash
elevenlabs agents twilio outbound_call \
  --agent-id "your-agent-id" \
  --agent-phone-number-id "your-phone-number-id" \
  --to-number "+1234567890" \
  --call-recording-enabled true
```

Provider-specific endpoints, configuration overrides and dynamic variables: [Outbound Calls Reference](references/outbound-calls.md).

## Managing agents

### With the CLI (recommended)

```bash
# List agents and check status
elevenlabs agents list
elevenlabs agents status

# Import agents from platform to local config
elevenlabs agents pull                      # Import all agents
elevenlabs agents pull --agent <agent-id>   # Import specific agent

# Push local changes to platform
elevenlabs agents push              # Upload configurations
elevenlabs agents push --dry-run    # Preview changes first

# Add tools
elevenlabs tools add-webhook "Weather API"
elevenlabs tools add-client "UI Tool"
```

### Project structure

The CLI creates this layout for managing agents:

```
your_project/
├── agents.json       # Agent definitions
├── tools.json        # Tool configurations
├── tests.json        # Test configurations
├── agent_configs/    # Individual agent configs
├── tool_configs/     # Individual tool configs
└── test_configs/     # Individual test configs
```

### SDK examples

```python
# List
agents = client.conversational_ai.agents.list()

# Get
agent = client.conversational_ai.agents.get(agent_id="your-agent-id")

# Update (partial - only include fields to change)
client.conversational_ai.agents.update(agent_id="your-agent-id", name="New Name")
client.conversational_ai.agents.update(agent_id="your-agent-id",
    conversation_config={
        "agent": {"prompt": {"prompt": "New instructions", "llm": "claude-sonnet-4"}}
    })

# Delete
client.conversational_ai.agents.delete(agent_id="your-agent-id")
```

Every configuration option and more SDK examples: [Agent Configuration](references/agent-configuration.md).

## Errors

```python
try:
    agent = client.conversational_ai.agents.create(...)
except Exception as e:
    print(f"API error: {e}")
```

Common ones: **401** (invalid key), **404** (not found), **422** (invalid config), **429** (rate limit).

## References

- [Installation Guide](references/installation.md) — SDK setup and migration
- [Agent Configuration](references/agent-configuration.md) — all config options and CRUD examples
- [Client Tools](references/client-tools.md) — webhook, client and system tools
- [Using the Procedure API](references/using-procedure-api.md) — procedure CLI and SDK flow, drafts and publish
- [Writing Procedures](references/writing-procedures.md) — trigger and content authoring, structured step reference and rules
- [Widget Embedding](references/widget-embedding.md) — website integration
- [Outbound Calls](references/outbound-calls.md) — phone call integrations
