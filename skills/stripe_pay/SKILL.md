---
name: stripe-pay
description: >-
  For sending funds from one Stripe business to another, transferring to a
  Stripe Profile handle or network ID, or answering whether an agent can pay
  a Stripe business. When the user has no exact handle or network ID, find or
  verify the recipient through Stripe Directory.
metadata:
  opencode/autoinvoke: true
  short-description: Send funds to Stripe businesses
allowed-tools:
  - Bash(stripe directory *)
  - Bash(stripe pay *)
  - Bash(stripe whoami *)

---

# Paying another Stripe business

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

`stripe pay` moves money from the authenticated Stripe business to another Stripe business named by its [Stripe Profile](https://docs.stripe.com/get-started/account/profile.md) handle, e.g. `@recipient`.

This is strictly business-to-business: both sides need a [Stripe Profile](https://docs.stripe.com/get-started/account/profile.md), and additionally:

- The sender needs a funded [financial account](https://docs.stripe.com/money-management.md).
- The receiver needs an eligible transfer destination attached to their [Stripe Profile](https://docs.stripe.com/get-started/account/profile.md).

For financial-account details, read [Money Management](https://docs.stripe.com/money-management.md). The command works out the recipient's payout configuration — the payout may land in an attached financial account or a linked bank account — and reports the fee and delivery timing before anything is confirmed. Never assume a transfer is free or instant.

## Safety rules

1. Send money only when the user explicitly asks for the transfer.
2. Before running any command that can move money, show the exact `stripe pay ...` command and get confirmation.
3. Start with `--agent` or `--json` so the user can review the details first.
4. Add `-y` / `--yes` only after the user confirms the reviewed transfer.
5. Guess nothing: not intent, username, financial account ID, amount, currency, internal note, memo, or any other detail. Confirm with the user.
6. Never print full API keys back to the user.

## Pick the right workflow

Read the relevant documentation before acting:

| Goal | Documentation |
| --- | --- |
| Find or verify a recipient when no exact handle or network ID was provided | [Use Stripe Directory with AI agents](https://docs.stripe.com/directory.md#agents) |
| Review, send, handle approval, resume, or dry-run a transfer | [`stripe pay` CLI reference](https://docs.stripe.com/cli/pay) |
| Create or manage a Stripe Profile, including a recipient's transfer destination | [Stripe Profile](https://docs.stripe.com/get-started/account/profile.md) |
| Set up or understand an eligible financial account | [Money Management](https://docs.stripe.com/money-management.md) |

## When setup is missing

If `stripe pay` reports missing setup, stop the transfer. Explain what is missing and the next step, after reading the documentation for that requirement from the table above:

- **Sender has no [Stripe Profile](https://docs.stripe.com/get-started/account/profile.md):** tell the user to create one.
- **Sender has no eligible financial account:** tell the user to set up Global Payouts with an eligible financial account.
- **Sender missing both:** both setup steps must be completed before retrying.
- **Recipient has no eligible transfer destination** linked to their Stripe Profile: the recipient must finish that setup first; do not retry until it is corrected.
- **Recipient missing or invalid:** follow the [Stripe Directory agent workflow](https://docs.stripe.com/directory.md#agents), and ask the user for the exact handle or network ID if they have it.

Point the user at the right Dashboard page for sender setup:

- Stripe Profile: https://dashboard.stripe.com/profiles → **Get started**
- Global Payouts with an eligible financial account: https://dashboard.stripe.com/balance/financial-accounts → **Get started**
