---
name: popups
description: Create and optimise popups, modals, overlays, slide-ins, sticky bars and announcement banners for conversion — exit intent, scroll triggers, email capture and lead-capture overlays. Forms outside popups and general page conversion belong to cro.
metadata:
  opencode/autoinvoke: true
  version: 2.0.0
---

# Popups That Convert Without Annoying

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Design interrupt-style elements that earn their interruption: converting well without irritating users or cheapening the brand. Read `.agents/product-marketing.md` first if it exists (or `.claude/product-marketing.md`, or legacy `product-marketing-context.md`), asking only for what it lacks. Before recommending, establish the purpose (email capture, lead-magnet delivery, discount, announcement, exit save, feature promotion, feedback), the current state (existing performance, triggers in use, complaints, mobile experience), and the traffic context (sources, new versus returning, page types).

## Three principles

**Timing is everything.** Too early is an annoying interruption; too late is a missed opportunity; the right moment feels like a helpful offer arriving exactly when needed. **Value must be obvious** — a clear immediate benefit, relevant to the page, worth stopping for. **Respect the user** — easy dismissal, no traps or tricks, preferences remembered, experience intact.

## Choosing a trigger

- **Time-based:** avoid "after 5 seconds"; 30-60 seconds indicates proven engagement. Suits general visitors.
- **Scroll-based:** typically 25-50% depth, signalling content engagement. Suits blog posts and long-form; "You're halfway through — get more like this".
- **Exit intent:** cursor movement toward closing or leaving; a last chance, strong for e-commerce and lead generation. On mobile, substitute back-button or scroll-up signals.
- **Click-triggered:** user-initiated, so zero annoyance. Ideal for lead magnets, gated content and demos — "Download PDF" opens the form.
- **Page-count/session-based:** after X pages, indicating research or comparison behaviour; "Been comparing? Here's a summary…"
- **Behaviour-based:** cart abandonment, pricing-page visits, repeat page views — high-intent segments.

## Popup types

**Email capture** — newsletter subscription. Lead with a specific benefit, not "Subscribe"; one field (email only); consider an incentive. Copy runs headline (benefit or curiosity hook), subhead (what they get, how often), CTA naming the action ("Get Weekly Tips").

**Lead magnet** — content exchanged for email. Show the cover or preview, promise something specific and tangible, keep fields minimal (email, maybe name), set instant-delivery expectations.

**Discount/promotion** — first purchase or conversion. State the discount plainly (10%, $20, free shipping), add a deadline for urgency, one use per visitor, code easy to apply.

**Exit intent** — last-chance conversion. Acknowledge the departure, offer something different from the entry popup, answer common objections, give one final reason: "Wait! Before you go…", "Forget something?", "Get 10% off your first order", "Questions? Chat with us".

**Announcement banner** — site-wide communication at the top, sticky or static: one clear message, dismissable, linking to detail, and time-limited rather than permanent.

**Slide-in** — gentler engagement from a corner or the bottom, never blocking content, easy to dismiss or minimise; good for chat, support and secondary CTAs.

## Design

Visual hierarchy in order: headline largest and first seen, then the value proposition, then the form or CTA as the obvious action, then an easy-to-find close option. Desktop width typically 400-600px, never full-screen; mobile full-width at bottom or centre, not full-screen, always leaving room to close. The close button stays visible (top right by convention — users who cannot find it bounce entirely), large enough to tap, with a "No thanks" text alternative and click-outside-to-close. Mobile cannot detect exit intent, full-screen overlays feel aggressive, bottom slide-ups work well, and touch targets and dismiss gestures need generosity. Imagery is optional — a product image or preview, a face where relevant for trust, kept minimal for speed; copy alone can work.

## Copy formulas

Headlines: benefit-driven ("Get [result] in [timeframe]"), question ("Want [desired outcome]?"), command ("Don't miss [thing]"), social proof ("Join [X] people who…"), curiosity ("The one thing [audience] always get wrong about [topic]"). Subheadlines expand the promise, answer objections ("No spam, ever") and set expectations ("Weekly tips in 5 min"). CTA buttons work best in first person ("Get My Discount"), specific ("Send Me the Guide", never "Submit") and value-focused ("Claim My 10% Off"). Decline options stay polite — "No thanks", "Maybe later", "I'm not interested" — never guilt-tripping ("No, I don't want to save money").

## Frequency, targeting, page rules

Cap at once per session, remember dismissals via cookie or localStorage, wait 7-30 days before showing again, and respect the choice. Target by new versus returning visitors, traffic source (matching the ad message), and page type; exclude converted users and recent dismissers. Keep popups out of checkout and conversion flows, treat blog and product pages differently, and match the offer to page context.

## Compliance and accessibility

GDPR and privacy: clear consent language, a privacy-policy link, no pre-checked opt-ins, honoured unsubscribe and preferences. Accessibility: keyboard navigation (Tab, Enter, Esc), focus trapped while open, screen-reader compatibility, sufficient contrast, never colour alone carrying meaning. Google penalises intrusive interstitials, especially on mobile; cookie notices, age verification and reasonable banners are allowed, full-screen-before-content on mobile is not.

## Measurement

Track impression rate, conversion rate (impressions to submissions), close rate, engagement rate and time to close; instrument views, form focus, submission attempts and successes, close-button clicks, outside clicks and Escape presses. Typical benchmarks: email popups convert 2-5%, exit intent 3-10%, click-triggered 10%+ because the audience self-selects.

## Deliverable

A popup design specifies type, trigger, targeting, frequency, full copy (headline, subhead, CTA, decline) and design notes including mobile. For multiple popups, list each with purpose, trigger and audience, plus conflict rules preventing overlap. Add test hypotheses with expected outcomes.

## Proven combinations

**E-commerce:** entry/scroll first-purchase discount, exit-intent bigger discount or reminder, cart-abandonment completion prompt. **B2B SaaS:** click-triggered demo and lead magnets, scroll-triggered newsletter, exit-intent trial reminder or content offer. **Content/media:** scroll-based newsletter after engagement, page-count subscription after repeat visits, exit-intent "don't miss future content". **Lead generation:** time-delayed general list building, click-triggered specific magnets, exit-intent final capture.

## Experiment ideas

**Placement and format:** top bar versus below-header banner, sticky versus static, full-width versus contained, countdown timer or not; centre modal versus corner slide-in, full-screen versus smaller modal, bottom bar versus corner popup, top announcements versus bottom slideouts; sizes on desktop and mobile, left versus right corner, visibility without blocking content.

**Triggers:** exit intent versus 30-second delay versus 50% scroll; delays of 10s/30s/60s; scroll depths of 25%/50%/75%; page-count thresholds; intent prediction, specific-page triggers, new-versus-returning targeting, referral-source targeting; click-triggered magnets, button versus link triggers, in-content versus sidebar triggers.

**Messaging:** attention-grabbing versus informational headlines, "limited-time offer" versus "new feature alert", urgency versus value copy, headline length and specificity; CTA text and button contrast, primary-plus-secondary versus single CTA, friendly versus neutral decline text; countdown timers, images or none, product preview versus generic imagery, social proof included or not.

**Personalisation:** dynamic content from visitor data, industry-specific variants, tailoring to pages visited, progressive profiling over time; new/returning messaging, traffic-source segments, engagement-level targeting, excluding the already-converted.

**Frequency and rules:** once per session versus once per week, dismissal cool-down length, dismiss behaviours, escalating offers across visits.

## Questions to ask

Primary goal? Current popup performance? Traffic sources being optimised for? What incentive can be offered? Compliance requirements such as GDPR? Mobile versus desktop split?

## Related skills

**lead-magnets** (what the popup promotes) · **cro** (the form inside, and the page around it) · **emails** (after conversion) · **ab-testing** (testing variations)
