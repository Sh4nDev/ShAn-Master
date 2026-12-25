---
name: "contract-and-proposal-writer"
description: "Draft freelance contracts, proposals, SOWs, NDAs, and MSAs for US, EU, UK, or DACH jurisdictions as structured Markdown with docx conversion steps. Not legal advice."
---

# Contracts and Proposals

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

**Tier:** POWERFUL · **Category:** Business Growth · **Domain:** Legal Documents, Business Development, Client Relations

Produce jurisdiction-aware business documents — freelance contracts, project proposals, statements of work, NDAs, MSAs — as structured Markdown, with instructions for converting to docx. Coverage: US (Delaware), EU (GDPR), UK, and DACH (German law).

**This is not a substitute for legal counsel.** Treat templates as strong starting points and have an attorney review high-value or complex engagements.

Capabilities: fixed-price and hourly development contracts; proposals with timeline/budget breakdowns; SOWs with deliverables matrices; mutual and one-way NDAs; MSAs; jurisdiction-specific clauses; GDPR data processing addenda for EU/DACH.

Use it when starting a client engagement needing a contract fast, when a client requests a priced proposal with timeline, for partnership/vendor MSAs, to protect IP or confidential information, or when an EU/DACH project needs GDPR data clauses.

## Key clause options

| Clause | Options |
|---|---|
| Payment terms | Net-30, milestone-based, monthly retainer |
| IP ownership | Work-for-hire (US), assignment (EU/UK), licence-back |
| Liability cap | 1× contract value standard, 3× high-risk |
| Termination | For cause with 14-day cure; convenience on 30/60/90 days' notice |
| Confidentiality | 2–5 year term, perpetual for trade secrets |
| Warranty | "As-is" disclaimer, limited 30/90-day fix warranty |
| Dispute resolution | Arbitration (AAA/ICC), jurisdiction courts |

## Workflow

**1. Gather requirements.** Ask: document type (contract/proposal/SOW/NDA/MSA); jurisdiction (US-Delaware/EU/UK/DACH); engagement type (fixed-price/hourly/retainer); parties with names, roles, business addresses; scope in 1–3 sentences; total value or hourly rate; start/end dates or duration; special requirements (IP assignment, white-label, subcontractors).

**2. Select template.** Fixed-price dev contract → Template A; consulting retainer → Template B; SaaS partnership → Template C; mutual NDA → NDA-M; one-way NDA → NDA-OW; SOW → SOW base. NDAs adapt per jurisdiction.

**3. Generate and fill.** Complete every [BRACKETED] placeholder; flag missing data as "REQUIRED".

**4. Convert to DOCX** with pandoc (`brew install pandoc` on macOS, `apt install pandoc` on Ubuntu):

```bash
pandoc contract.md -o contract.docx --reference-doc=reference.docx -V geometry:margin=1in
pandoc contract.md -o contract.docx --number-sections -V documentclass=article -V fontsize=11pt
pandoc contract.md -o contract.docx --reference-doc=company-template.docx
```

## Jurisdiction notes

**US (Delaware):** Delaware governing law; work-for-hire doctrine (Copyright Act §101); AAA Commercial Rules arbitration; non-competes enforceable within reasonable scope/time.

**EU (GDPR):** data processing addendum required when handling personal data; IP assignment may need a separate written deed in some member states; ICC or local-chamber arbitration.

**UK (post-Brexit):** English law; Patents Act 1977 / CDPA 1988 for IP; LCIA arbitration; UK GDPR for data.

**DACH:** BGB governs contracts; written form required for certain clauses (§126 BGB); authors always retain moral rights, so Nutzungsrechte must transfer explicitly; non-competes capped at 2 years with compensation (§74 HGB); German courts (Landgericht) or DIS arbitration; DSGVO mandatory for personal data; statutory notice periods (Kündigungsfristen) apply.

## Template A — fixed-price web development

```markdown
# SOFTWARE DEVELOPMENT AGREEMENT
Effective Date: [DATE]
Client: [CLIENT LEGAL NAME], [ADDRESS] ("Client")
Developer: [YOUR LEGAL NAME / COMPANY], [ADDRESS] ("Developer")

## 1. Services
Project: [PROJECT NAME] — [1-3 sentence scope]
Deliverables: [Deliverable 1] due [DATE]; [Deliverable 2] due [DATE]; [Deliverable 3] due [DATE]

## 2. Payment
Total Fee: [CURRENCY] [AMOUNT]
| Milestone | Amount | Due |
| Contract signing | 50% | On execution |
| Beta delivery | 25% | [DATE] |
| Final acceptance | 25% | Within 5 days of acceptance |
Late payments accrue interest at 1.5% per month.
Client has [10] business days to accept or reject deliverables in writing.

## 3. Intellectual Property
On full payment, Developer assigns all right, title, and interest in the Work
Product to Client as work made for hire (US) / by assignment of future
copyright (EU/UK). Developer may display the work in portfolio unless Client
requests confidentiality in writing within [30] days of delivery.
Pre-existing IP (tools, libraries, frameworks) stays Developer's property;
Client receives a perpetual, royalty-free licence to it as embedded.

## 4. Confidentiality
Each party protects the other's non-public information; the duty survives
termination for [3] years.

## 5. Warranties
Work Product will substantially conform to specifications for [90] days
post-delivery; material defects fixed free in that period. Otherwise "AS IS".

## 6. Liability
Developer's total liability is capped at fees paid under this Agreement.
Neither party is liable for indirect, incidental, or consequential damages.

## 7. Termination
For cause: material breach uncured [14] days after written notice.
For convenience: Client may end on [30] days' notice, paying for completed
work plus [10%] of remaining contract value.

## 8. Dispute Resolution
US: AAA Commercial Rules arbitration, [CITY], Delaware law.
EU/DACH: ICC/DIS arbitration, [CITY], German/English law.
UK: LCIA Rules, London, English law.

## 9. General
Entire agreement; amendments in writing signed by both parties;
Developer is an independent contractor, not an employee.

CLIENT: _________________________ Date: _________ [CLIENT NAME], [TITLE]
DEVELOPER: _________________________ Date: _________ [YOUR NAME], [TITLE]
```

## Template B — monthly consulting retainer

```markdown
# CONSULTING RETAINER AGREEMENT
Effective Date: [DATE] · Client: [CLIENT LEGAL NAME] · Consultant: [YOUR NAME / COMPANY]

## 1. Services
[DOMAIN, e.g. "CTO advisory and technical architecture"], up to [X] hours/month.
Unused hours [do / do not] roll over (max [X] banked).
Overflow billed at [CURRENCY] [RATE]/hr.

## 2. Fees
Monthly retainer [CURRENCY] [AMOUNT], due on the 1st, by bank transfer /
Stripe / SEPA direct debit. Late payment: 2% monthly interest after a
[10]-day grace period.

## 3. Term and Termination
Initial term [3] months from [DATE]; auto-renews monthly unless either party
gives [30] days' written notice. Immediate termination for material breach
uncured after [7] days. Work in progress delivered within [5] business days
of termination.

## 4. Intellectual Property
Work product belongs to [Client / Consultant / jointly]; advisory output is
Client property on full payment.

## 5. Exclusivity
Option A (non-exclusive): Consultant may serve other clients.
Option B (partial): no work for Client's direct competitors during the term
and [90] days after.

## 6. Confidentiality and Data Protection
EU/DACH: where personal data is processed for Client, execute a DPA under
Art. 28 GDPR.

## 7. Liability
Aggregate liability capped at [3x] fees paid in the [3] months before the claim.

Signatures as in Template A.
```

## Template C — SaaS partnership

```markdown
# SAAS PARTNERSHIP AGREEMENT
Effective Date: [DATE] · Provider: [NAME], [ADDRESS] · Partner: [NAME], [ADDRESS]

## 1. Purpose
Provider grants Partner [reseller / referral / white-label / integration]
rights to [PRODUCT NAME] ("Software") under this Agreement.

## 2. Partnership Type
[ ] Referral: [X%] of first-year ARR per referred customer.
[ ] Reseller: [X%] discount off list price.
[ ] White-label: rebrand rights for [AMOUNT]/month platform fee.
[ ] Integration: API integration per Exhibit A.

## 3. Revenue Share
| Tier | Monthly ARR Referred | Commission |
| Bronze | < $10,000 | [X]% |
| Silver | $10,000-$50,000 | [X]% |
| Gold | > $50,000 | [X]% |
Paid Net-30 after month close, minimum $[500] threshold.

## 4. Intellectual Property
Each party keeps its own IP; no implied licences. Partner may use Provider's
marks per the Brand Guidelines (Exhibit B).

## 5. Data and Privacy
Each party is an independent controller for its own customers; joint
processing needs a separate DPA (Exhibit C, EU/DACH).

## 6. Term
Initial [12] months, annual renewal unless [90] days' notice; termination
for cause after a [30]-day cure period.

## 7. Limitation of Liability
Each party capped at [1x] fees paid/received in the prior [12] months;
mutual indemnification for IP claims arising from own products.

Signatures, exhibits, governing law per jurisdiction.
```

## GDPR data processing addendum (EU/DACH block)

```markdown
## DATA PROCESSING ADDENDUM (Art. 28 GDPR)
Controller: [CLIENT NAME] · Processor: [CONTRACTOR NAME]
Subject matter: processing solely to perform the main Agreement.
Data subjects: [end users, employees, customers]
Personal data: [names, email addresses, usage data]
Duration: term of the main Agreement; deletion within [30] days of termination.
Processor obligations: process only on documented instructions; authorised
persons committed to confidentiality; Art. 32 technical/organisational
measures; assist with data-subject rights; no sub-processors without prior
written consent; delete or return all personal data on termination.
Sub-processors: [AWS/GCP/Azure], [Region], cloud hosting; [Other], [Location], [Purpose].
Transfers outside EEA covered by: [ ] SCCs [ ] Adequacy Decision [ ] BCRs
```

## Pitfalls

Missing IP assignment language — "work for hire" alone is insufficient in the EU, and DACH needs explicit Nutzungsrechte transfer. Vague acceptance criteria — define acceptance (written sign-off, days to reject). No change-order process — scope creep kills fixed-price work, so clause out-of-scope work. Jurisdiction mismatch — Delaware law on a German-only project creates enforcement problems. No liability cap — one bug could mean unlimited damages. Oral amendments — require written ones.

## Best practices

Prefer milestone payments over net-30 above $10K to reduce cash-flow risk. In EU/DACH always check whether a DPA is needed (any personal data means yes). In DACH include an explicit Schriftformklausel (written-form clause). Add force majeure beyond 3 months. Define retainer response-time SLAs (e.g. 4h urgent / 24h normal). Version-control templates and track changes with `git diff`. Review annually as law and GDPR enforcement evolve. NDAs should specify return/destruction of confidential materials on termination.
