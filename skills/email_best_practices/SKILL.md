---
name: email-best-practices
description: Build email features that deliver — fix spam placement and high bounces, set up SPF/DKIM/DMARC, implement capture and double opt-in, meet CAN-SPAM/GDPR/CASL compliance, handle webhooks and retry logic, make emails accessible, and decide transactional vs marketing.
license: MIT
metadata:
  opencode/autoinvoke: true
  author: Resend
  version: "1.0.2"
  homepage: https://resend.com/agent-skills
  source: https://github.com/resend/email-best-practices
  openclaw:
    links:
      repository: https://github.com/resend/email-best-practices
      documentation: https://resend.com/docs/email-best-practices-skill
---

# Email That Delivers, Complies, and Reads Well

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Guidance for building deliverable, compliant, user-friendly email systems end to end.

## How the pieces fit

```text
[User] → [Email Form] → [Validation] → [Double Opt-In]
                                              ↓
                                    [Consent Recorded]
                                              ↓
[Suppression Check] ←──────────────[Ready to Send]
        ↓
[Idempotent Send + Retry] ──────→ [Email API]
                                       ↓
                              [Webhook Events]
                                       ↓
              ┌────────┬────────┬─────────────┐
              ↓        ↓        ↓             ↓
         Delivered  Bounced  Complained  Opened/Clicked
                       ↓        ↓
              [Suppression List Updated]
                       ↓
              [List Hygiene Jobs]
```

Capture validates the address, double opt-in records consent, and nothing sends before a suppression check. Sending is idempotent with retries so failures do not duplicate mail. Webhook events then close the loop: bounces and complaints update suppression, and hygiene jobs keep the list clean.

## Reference map

| Need | Reference |
|---|---|
| SPF/DKIM/DMARC setup, spam fixes | [Deliverability](./references/deliverability.md) |
| Password reset, OTP, confirmations | [Transactional Emails](./references/transactional-emails.md) |
| Planning which emails an app needs | [Transactional Email Catalog](./references/transactional-email-catalog.md) |
| Newsletter signup, address validation | [Email Capture](./references/email-capture.md) |
| Newsletters and promotions | [Marketing Emails](./references/marketing-emails.md) |
| CAN-SPAM/GDPR/CASL compliance | [Compliance](./references/compliance.md) |
| Transactional vs marketing decision | [Email Types](./references/email-types.md) |
| Retries, idempotency, error handling | [Sending Reliability](./references/sending-reliability.md) |
| Delivery events and webhook setup | [Webhooks & Events](./references/webhooks-events.md) |
| Bounces, complaints, suppression | [List Management](./references/list-management.md) |
| Screen readers, alt text, contrast | [Accessibility](./references/accessibility.md) |

## Where to start

**New app:** plan the email set from the [Catalog](./references/transactional-email-catalog.md) — password reset, verification, and the rest — then configure DNS authentication in [Deliverability](./references/deliverability.md) before the first send.

**Spam problems:** start with [Deliverability](./references/deliverability.md); authentication failures are the commonest cause, and Gmail/Yahoo reject unauthenticated mail.

**Marketing email:** follow capture → compliance → sending practice: [Email Capture](./references/email-capture.md) for consent, [Compliance](./references/compliance.md) for legal requirements, [Marketing Emails](./references/marketing-emails.md) for craft.

**Production-ready sending:** add [Sending Reliability](./references/sending-reliability.md) for retry and idempotency, [Webhooks & Events](./references/webhooks-events.md) for delivery tracking, and [List Management](./references/list-management.md) for bounce handling.

**Accessibility:** most emails fail basic checks; [Accessibility](./references/accessibility.md) covers `lang`/`dir`, presentational tables, headings, alt text, `<title>`, and contrast.
