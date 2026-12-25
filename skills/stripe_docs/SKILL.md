---
name: stripe-docs
description: >-
  Reach for this whenever Stripe documentation or API reference needs reading,
  searching, or looking up. Prefer it over curl or WebFetch for anything on
  docs.stripe.com, including gated pages.
metadata:
  opencode/autoinvoke: true
  short-description: Read and search Stripe documentation from the terminal
allowed-tools:
  - Bash(stripe docs *)
  - Bash(stripe login)
  - Bash(stripe version)

---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

For [docs.stripe.com](https://docs.stripe.com/.md) content, go through `stripe docs` rather than pulling pages directly with `curl` or `WebFetch`. If the CLI is missing, [install the Stripe CLI](https://docs.stripe.com/cli/install) first.

Keep the CLI current. Anything older than v1.50.9 must be [upgraded](https://docs.stripe.com/cli/install) before gated documentation becomes accessible.

Why this route:

- Markdown comes back automatically
- Gated pages work too, once the user has signed in with `stripe login`
- It is built for agents and terminal workflows

## Open a page by its web path

```bash
stripe docs /payments
```

## Search by keyword

```bash
stripe docs search "payment intents"
```

## Look up the API reference

```bash
# By resource name
stripe docs api product

# By HTTP method and path
stripe docs api GET /v1/products

# By event type
stripe docs api product.created
```
