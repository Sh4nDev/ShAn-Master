---
name: signup
description: Use to improve signup, registration, account creation and trial activation flows — form friction, drop-off and abandonment, too many steps or fields, low trial conversion, or people simply not completing registration. Post-signup onboarding belongs to onboarding; lead-capture forms that do not create accounts belong to cro.
metadata:
  opencode/autoinvoke: true
  version: 2.0.1
---

# Signup Flow Optimisation

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Make account creation feel small: less friction, higher completion, and users set up to actually activate afterwards.

## Assess before recommending

Check `.agents/product-marketing.md` first (older setups: `.claude/product-marketing.md` or the legacy `product-marketing-context.md`) and ask only about what it does not answer.

Pin down the flow type — free trial, freemium, paid account, waitlist or early access, B2B or B2C. Then the current state: how many steps or screens, which fields are required, the present completion rate, and where people abandon. Finally the constraints: what data is genuinely needed at signup, any compliance requirements, and what happens immediately after.

## Core principles

**Every field costs conversions.** Interrogate each one: is it truly needed before the product can be used, can it be collected later through progressive profiling, or can it be inferred from data already held? In practice, email (or phone) and password are essential; name is often needed; company, role, team size, phone and address can usually wait.

**Value before commitment.** Ask what can be shown or given before an account exists, and whether the product can be experienced first. Reversing the order — value first, signup second — removes the biggest psychological barrier.

**Lower the perceived effort.** Show progress in multi-step flows, group related fields, choose smart defaults, and pre-fill whatever is already known.

**Remove uncertainty.** State expectations plainly ("Takes 30 seconds"), show what happens after signup, and allow no surprises such as hidden requirements or unexpected extra steps.

## Field by field

**Email.** One field only — no confirmation twin. Validate format inline, catch common typos (gmial.com for gmail.com), and write clear errors.

**Password.** Provide a show/hide eye toggle, state requirements up front rather than after a failure, hint at passphrases, and update requirement indicators as the user types. Allow pasting, prefer a strength meter over rigid rules, and consider passwordless options.

**Name.** Test a single "Full name" field against a first/last split. Require it only if it is used immediately, for personalisation; otherwise make it optional.

**Social auth.** Place it prominently — it often out-converts email — with options matched to the audience: Google, Apple and Facebook for B2C; Google, Microsoft and SSO for B2B. Separate it visually from the email form, and consider making "Sign up with Google" the primary path.

**Phone.** Defer unless essential, such as SMS verification or calling leads. If required, explain why, use the proper input type with country-code handling, and format as they type.

**Company.** Defer where possible, auto-suggest while typing, and infer from the email domain when you can.

**Use case or role.** Better asked in onboarding. If it must appear at signup, keep it to one question and use progressive disclosure instead of showing every option at once.

## One step or several

Single-step suits three or fewer fields, simple B2C products, and high-intent visitors arriving from ads or a waitlist. Multi-step suits more than 3–4 fields, complex B2B products needing segmentation, and collecting different kinds of information.

Multi-step done well: a progress indicator, easy questions first (name, email) and harder ones after psychological commitment, each step completable in seconds, back navigation allowed, and progress saved so a refresh loses nothing. The progressive-commitment pattern runs email only, then password and name, then optional customisation questions.

## Trust, errors and microcopy

At the form itself, reassure honestly: "No credit card required" if true, "Free forever" or "14-day free trial", a privacy note such as "We'll never share your email", security badges where relevant, and a testimonial beside the form.

Validate inline rather than only on submit. Errors should be specific and recoverable — "Email already registered" needs a path forward — must never clear the form, and should move focus to the problem field.

Placeholders are for examples, not labels. Keep labels visible, because placeholders vanish while typing and leave users unsure what they are filling in. Help text only where needed, placed close to its field.

## Mobile

Touch targets at least 44px tall, correct keyboard types (email, tel), autofill support, less typing through social auth and pre-fill, a single-column layout, a sticky call-to-action, and testing on real devices.

## After submit

Confirm success clearly and name the immediate next step. Where email verification is required, explain what to do, make resending easy, remind users to check spam, and let them correct a wrong address. Consider delaying verification until it is actually necessary, offering a magic link instead of a password, letting people explore while verification is pending, and re-engaging clearly if verification stalls.

## Measurement

Track form start rate (landed to started), completion rate (started to submitted), field-level drop-off, time to complete, error rate per field, and mobile versus desktop completion. Instrument each field's focus, blur and error events, step progression in multi-step flows, the social-auth versus email split, and time between steps.

## How to report

Audit findings each carry the issue, why it matters (with estimated impact where possible), the specific fix, and a High/Medium/Low priority. Recommended changes group into quick wins achievable same-day, high-impact work at week-level effort, and hypotheses to A/B test. A requested redesign specifies the field set with rationale, field order, copy for labels, placeholders, buttons and errors, and visual layout guidance.

## Patterns that work

- **B2B SaaS trial:** email and password or Google auth, then name and company with optional role, then onboarding
- **B2C app:** Google/Apple auth or email, straight into the product, profile completion later
- **Waitlist:** email only, an optional role or use-case question, then confirmation
- **E-commerce:** guest checkout by default, optional account creation after purchase, or one-click social auth

## Experiments worth running

**Layout and structure:** single-step versus multi-step; progress bar versus none; one versus two columns; embedded form versus a dedicated page; horizontal versus vertical alignment.

**Fields:** cutting to email and password only; adding or removing phone; single name versus first/last split; adding or removing company; required versus optional balance.

**Authentication:** adding SSO (Google, Microsoft, GitHub, LinkedIn); SSO prominent versus email prominent; which SSO options resonate with this audience; SSO-only versus SSO plus email.

**Visual design:** CTA colour and size; plain background versus product visuals; card container versus minimal; mobile-specific layout.

**Copy:** headline variants above the form; button text such as "Create Account" versus "Start Free Trial" versus "Get Started"; trial length stated in the CTA; value-proposition emphasis in the header; minimal versus descriptive labels; placeholder wording; error clarity and tone; password requirements shown up front versus on error.

**Trust elements:** social proof beside the form; security or compliance badges; "No credit card required" messaging; privacy assurance copy.

**Trial and commitment:** card required versus not; trial length at 7, 14 or 30 days; freemium versus trial; limited features versus full access; verification required, delayed or removed; CAPTCHA's effect on completion; explicit terms checkbox versus implicit acceptance; phone verification for high-value accounts.

**Post-submit:** next-step messaging clarity; instant access versus email confirmation first; personalised welcome based on signup data; auto-login versus requiring a login.

## Questions and routing notes

Ask for the current completion rate, whether field-level drop-off analytics exist, what data is absolutely required before product use, any compliance or verification requirements, and what happens immediately after signup.

Where a signup needs enriched company data for a sales-assisted handoff, use the [revops inbound-routing playbook](https://github.com/coreyhaines31/marketingskills/blob/main/skills/revops/references/inbound-routing.md). Keep account creation independent of enrichment availability: an enrichment timeout or an ambiguous company match must never become an implicit rejection of the signup.

Neighbours: **onboarding** for what follows signup, **cro** for lead-capture and contact forms and for the landing page feeding signup, **ab-testing** for testing changes.
