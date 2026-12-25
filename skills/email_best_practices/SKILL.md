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

`text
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
`

Capture validates the address, double opt-in records consent, and nothing sends before a suppression check. Sending is idempotent with retries so failures do not duplicate mail. Webhook events then close the loop: bounces and complaints update suppression, and hygiene jobs keep the list clean.

## Reference map

| Need | Reference |
|---|---|
| SPF/DKIM/DMARC setup, spam fixes | Deliverability |
| Password reset, OTP, confirmations | Transactional Emails |
| Planning which emails an app needs | Transactional Email Catalog |
| Newsletter signup, address validation | Email Capture |
| Newsletters and promotions | Marketing Emails |
| CAN-SPAM/GDPR/CASL compliance | Compliance |
| Transactional vs marketing decision | Email Types |
| Retries, idempotency, error handling | Sending Reliability |
| Delivery events and webhook setup | Webhooks & Events |
| Bounces, complaints, suppression | List Management |
| Screen readers, alt text, contrast | Accessibility |

## Where to start

**New app:** plan the email set from the Catalog — password reset, verification, and the rest — then configure DNS authentication in Deliverability before the first send.

**Spam problems:** start with Deliverability; authentication failures are the commonest cause, and Gmail/Yahoo reject unauthenticated mail.

**Marketing email:** follow capture → compliance → sending practice: Email Capture for consent, Compliance for legal requirements, Marketing Emails for craft.

**Production-ready sending:** add Sending Reliability for retry and idempotency, Webhooks & Events for delivery tracking, and List Management for bounce handling.

**Accessibility:** most emails fail basic checks; Accessibility covers `lang`/`dir`, presentational tables, headings, alt text, `<title>`, and contrast.
