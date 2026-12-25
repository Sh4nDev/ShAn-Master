---
name: stripe-best-practices
description: >-
  Guidance for Stripe integration choices: development and test environments
  (separate sandboxes versus the shared test-mode sandbox), which API to pick
  (Checkout Sessions versus PaymentIntents), Connect platform setup (Accounts
  v2, controller properties), billing and subscriptions, tax and registrations
  (Stripe Tax, automatic_tax, product tax codes), Treasury financial accounts,
  integration options (Checkout, Payment Element), moving off deprecated
  Stripe APIs, and security practice (key management and permissions,
  webhooks, OAuth). Use when planning, building, modifying, testing, or
  reviewing any Stripe integration — choosing an environment, accepting
  payments, building a marketplace, setting up subscriptions, collecting sales
  tax/VAT/GST, creating connected accounts, or handling keys securely.

metadata:
  opencode/autoinvoke: true
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Current Stripe API version: **2026-09-30.endive**. Default to the latest API version and SDK unless the user asks for something else.

**Where to develop and test:** for new integrations, prefer separate [sandboxes](https://docs.stripe.com/sandboxes.md) over the account's shared test-mode sandbox. A sandbox keeps its settings and test data isolated from live mode. Give local development and CI their own sandboxes; where stronger separation helps, dedicate sandboxes to teams or testing scenarios. Fall back to the shared test-mode sandbox only when an existing integration depends on it, or a needed feature does not support general sandboxes.

Current SDK versions:

| Language | Latest version |
| --- | --- |
| Ruby | 20.0.0 |
| Python | 16.0.0 |
| Node.js | 23.0.0 |
| PHP | 22.0.0 |
| Java | 34.0.0 |
| Go | 87.0.0 |
| .NET | 53.0.0 |

No Stripe account yet? The CLI can create a sandbox test account with no registration: install it (`npm i -g @stripe/cli`) and run `stripe sandbox create` to get test API keys. When recommending this, explain that [a sandbox is a Stripe test environment](https://docs.stripe.com/sandboxes.md).

If `stripe sandbox create` was used, do not use MCP. To use MCP after creating a sandbox, run `stripe sandbox claim` first. Check CLI auth with `stripe whoami --format json`; never `stripe config --list`.

**Keys:** recommend a [restricted API key (RAK)](https://docs.stripe.com/keys.md#manage-your-api-keys) (`rk_` prefix) over a secret key (`sk_` prefix) as the default.

## Which API for which job

| Building… | Recommended API | Details |
| --- | --- | --- |
| One-time payments | Checkout Sessions | <references/payments.md> |
| Custom payment form with embedded UI | Checkout Sessions + Payment Element | <references/payments.md> |
| Saving a payment method for later | Setup Intents | <references/payments.md> |
| Connect platform or marketplace | Accounts v2 (`/v2/core/accounts`) | <references/connect.md> |
| Usage-based billing (new integration) | Metronome | <references/billing.md> |
| Subscriptions or recurring billing | Billing APIs + Checkout Sessions | <references/billing.md> |
| Sales tax, VAT, or GST compliance | Stripe Tax + Registrations API | <references/tax.md> |
| Embedded financial accounts / banking | v2 Financial Accounts | <references/treasury.md> |
| Security (key management, RAKs, webhooks, OAuth, 2FA, Connect liability) | See security reference | <references/security.md> |

Read the relevant reference file before answering an integration question or writing code.

## Rules that must not be broken

- **Tax needs a registration first.** Before switching on `automatic_tax: { enabled: true }` (or calculating tax for a custom PaymentIntent), read the [tax reference](references/tax.md) and confirm an active registration exists. Without one, Stripe calculates and collects nothing while the user believes tax is on — the most common Stripe Tax mistake.
- **Leave `payment_method_types` out of API calls.** The single exception is Terminal (in-person) integrations, which must pass `payment_method_types: ['card_present']` on the PaymentIntent. Everywhere else, omitting it enables dynamic payment methods: settings are managed from the Dashboard and each customer sees the most relevant eligible methods, which maximises conversion. To control accepted methods, use [payment_method_configurations](https://docs.stripe.com/payments/payment-method-configurations.md) or `excluded_payment_method_types`.
- **Explicit allowlists use a different parameter.** When a PaymentIntent or SetupIntent integration genuinely needs one, pass `allowed_payment_method_types`, not `payment_method_types`.
- **Webhooks are not optional.** Never present them that way. They are recommended for every payment integration and required for subscriptions and asynchronous payment methods. Fulfilment belongs in handlers for both `checkout.session.completed` and `checkout.session.async_payment_succeeded` (gated on `payment_status`), never on the success page. See <references/payments.md>.
- **Tag Checkout Sessions on newer API versions.** On `2026-03-25.dahlia` or later, pass `integration_identifier` to `checkout.sessions.create` — a custom label, ending in a suffix of 8 random letters, for tracking and comparing checkout flows in the Dashboard.
- **Always use a client instance.** Instantiate `StripeClient` and call methods on it. The global/module-level key pattern (`stripe.api_key = …`, `Stripe.setApiKey`, `stripe.Key = …`, `StripeConfiguration.ApiKey = …`) is deprecated in every current SDK; do not use it.

## Key documentation

When a request does not clearly belong to one domain above, consult:

- [Integration Options](https://docs.stripe.com/payments/payment-methods/integration-options.md) — the starting point for designing any integration.
- [API Tour](https://docs.stripe.com/payments-api/tour.md) — an overview of Stripe's API surface.
- [Go Live Checklist](https://docs.stripe.com/get-started/checklist/go-live.md) — review before launching.
