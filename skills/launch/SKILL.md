---
name: launch
description: "Plan a product launch, feature announcement, or release: Product Hunt, beta and early access, waitlists, go-to-market phases, launch-day checklists, changelogs and release notes. Use whenever something is about to ship publicly. Ongoing marketing after launch belongs to marketing-ideas; the offer itself to offers."
metadata:
  opencode/autoinvoke: true
  version: 2.2.0
---

# Launch Strategy

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

A launch is not a single day with a confetti cannon. Done well it is a sequence: get the product into real hands early, learn from what they do, make noise at every stage, and let momentum compound. The strongest companies launch repeatedly — every feature and improvement is another chance to be noticed.

## Before starting

Check for product marketing context first: `.agents/product-marketing.md`, or `.claude/product-marketing.md`, or the legacy `product-marketing-context.md` in older setups. Read what exists before asking questions, and only ask about what it does not cover.

## The ORB framework: three kinds of channel

Every launch tactic sits in one of three buckets, and all of them should ultimately feed the first.

### Owned — channels you control

Your email list, blog, podcast, branded community (Slack, Discord), and your own website/product. You own the channel even if you do not own the audience, which means direct access with no algorithm or platform rules in between. Owned channels get more effective over time, carry no pay-to-play risk, and compound in value.

Start with one or two, matched to the audience: a blog when the industry lacks quality content, email when people want direct updates, a community when engagement is the point.

*Superhuman* is the classic case: an invite-only waitlist plus one-on-one onboarding, where every new user got a 30-minute live demo. Exclusivity, FOMO, and word of mouth all grew out of owned relationships — and years later the original onboarding materials still drive engagement.

### Rented — visibility on someone else's platform

Social media (Twitter/X, LinkedIn, Instagram), app stores and marketplaces, YouTube, Reddit. These give reach fast, but algorithms shift, rules change, and pay-to-play creeps up. Use one or two platforms where the audience actually is, drive that traffic into owned channels, and never let rented be the whole strategy.

*Notion* grew through Twitter, YouTube, and Reddit, where productivity enthusiasts already gathered, encouraging the community to share templates and workflows — but every viral post funnelled into signups and then targeted email onboarding.

Tactics by platform: Twitter/X threads that spark conversation and link to the newsletter; high-value LinkedIn posts leading to gated content or email signup; marketplace listings (Shopify, Slack) optimised to send people to your site.

Rented channels give speed, not stability. Capture the momentum by moving people into your owned ecosystem.

### Borrowed — someone else's audience

Guest posts, podcast interviews, newsletter features, collaborations (webinars, co-marketing, social takeovers), speaking at conferences and summits, influencer partnerships. This shortcuts the hardest part of launching, which is getting noticed at all.

Be proactive rather than waiting to be discovered:

1. List the industry leaders your audience follows
2. Pitch collaborations that win for both sides
3. Use tools like SparkToro or Listen Notes to find audience overlap
4. Set up affiliate or referral incentives — for channel-partner launches, [Introw](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/introw.md) manages deal registration and commissions

*TRMNL* sent a free e-ink display to YouTuber Snazzy Labs with no paid sponsorship, just hoping he would like it. The resulting in-depth review passed 500K views and drove over $500K in sales; an affiliate program kept promotion going afterwards.

Borrowed attention brings instant credibility, but it only pays if it converts into owned relationships.

## The readiness gate: should this launch at all?

Run this before the phased mechanics. Launch mechanics only pay off when the thing being launched is worth launching, and two opposite failure modes kill launches:

- **Stealth mode** — launching too late. Procrastination in a fancy suit: polishing in private, waiting for perfection, never shipping, never being discovered.
- **"Just one more feature"** — never launching at all, because every date slips for one more addition and scope creeps forever.

The middle path is Jason Cohen's **SLC — Simple, Lovable, Complete**, the antidote to a bare MVP that is minimal but unlovable:

- **Simple** — it does one thing, one clear job, done well. Not many things poorly.
- **Lovable** — people want to use it rather than tolerate it. An MVP asks users to suffer through a stripped-down experience "to give feedback"; SLC gives them something they would choose. If nobody would be sad to lose it, it is not lovable yet.
- **Complete** — a whole experience for that one thing, with no obvious holes. Complete at its chosen scope, not a teaser for a bigger promise.

The gate in practice: if it is not yet Simple, Lovable, and Complete, you are in "just one more feature" territory only when missing scope is the problem — otherwise you are in stealth mode and should ship. Cut scope until one thing is lovable and complete, then launch that. SLC gives a real launch now instead of a perfect launch never.

Quick check before the phases:

- [ ] Does it do one clearly defined thing? (Simple)
- [ ] Would a target user choose it, not just endure it? (Lovable)
- [ ] Is that one thing a whole experience, without glaring stubs? (Complete)
- [ ] Polishing past that bar? Stop — stealth mode. Ship.
- [ ] Still adding scope? Stop — "just one more feature". Cut back to SLC.

Pass the gate, then run the phases.

## Five phases, not one day

### Phase 1 — Internal launch

Friendly users first. Recruit early testers one-on-one to try it free, collect feedback on usability gaps and missing features, and make sure the prototype demos convincingly — it does not need to be production-ready. Goal: core functionality validated with people who will forgive rough edges.

### Phase 2 — Alpha launch

External users, controlled. Put up a landing page with an early-access signup form, announce that the product exists, and invite people individually. The MVP should now run in production, even while still evolving. Goal: first outside validation and a growing waitlist.

### Phase 3 — Beta launch

Widen early access while building external buzz. Work through the list with a mix of free and paid users, market with teasers about the problems solved, and recruit friends, investors, and influencers to test and share. Worth adding: a coming-soon page or waitlist, a "Beta" sticker in dashboard navigation, email invites to the early-access list, and an early-access toggle in settings for experimental features. Goal: buzz plus refinement from broader feedback.

### Phase 4 — Early access launch

Shift from small-scale testing to controlled expansion. Leak details deliberately — screenshots, feature GIFs, demos — gather quantitative usage data alongside qualitative feedback, run user research with engaged users (incentivised with credits), and optionally run a product/market-fit survey to sharpen messaging. Expansion either throttles invites in batches of 5–10% at a time, or invites everyone at once under early-access framing. Goal: validation at scale and readiness for full launch.

### Phase 5 — Full launch

Open the floodgates: self-serve signups, charging if it has not started, and a general-availability announcement across every channel. Touchpoints include customer emails, in-app popups and product tours, a website banner linking to launch assets, a "New" sticker in dashboard navigation, the blog announcement, social posts, and launch platforms such as Product Hunt, BetaList, and Hacker News. Goal: maximum visibility converting into paying users.

## Product Hunt, realistically

Product Hunt reaches tech-savvy early adopters and can add credibility — especially Product of the Day — plus PR coverage and backlinks. Against that: ranking well is very competitive, traffic spikes are short-lived, and the preparation load is real. It is a tool, not magic.

**Before launch day:** build relationships with influential supporters, content hubs, and communities; polish the listing — compelling tagline, strong visuals, a short demo video; study successful launches for what worked; engage in relevant communities by giving value before pitching; and prepare the team for all-day engagement.

**On the day:** treat it as an all-day event, answer every comment in real time, spark discussion, rally your existing audience to engage, and direct traffic back to your site to capture signups.

**Afterwards:** follow up with everyone who engaged, convert Product Hunt traffic into owned relationships (email signups), and keep momentum with post-launch content.

Two reference runs: **SavvyCal** (scheduling) optimised its landing page and onboarding first, built influencer relationships in advance, and answered every comment — finishing #2 Product of the Month. **Reform** (form builder) studied prior launches, crafted its tagline and visuals carefully, gave value in communities before pitching, treated launch day as all-day engagement, and captured signups — finishing #1 Product of the Day.

## After the announcement

The launch is not over when the post goes live; adoption and retention work starts then.

- **Educate new users** with an automated onboarding email sequence covering key features and use cases.
- **Reinforce** by including the announcement in the weekly, biweekly, or monthly roundup email for people who missed it.
- **Differentiate** with comparison pages showing why you are the obvious choice.
- **Update the site** with dedicated sections for the new feature or product.
- **Offer a hands-on preview** — a no-code interactive demo (Navattic and similar) so visitors can explore before signing up.

Building on existing momentum is far easier than starting cold, and every touchpoint reinforces the launch.

## Launching again and again

Regular updates sustain engagement better than one big event. Match marketing weight to update size:

- **Major updates** (new features, overhauls): a full campaign — blog post, email, in-app messages, social — for maximum exposure.
- **Medium updates** (integrations, UI enhancements): targeted announcement, email to relevant segments, in-app banner. No full fanfare needed.
- **Minor updates** (bug fixes, small tweaks): changelog and release notes, signalling steady improvement without dominating marketing.

Announcement tactics that keep this working: stagger releases instead of shipping everything at once, so momentum has somewhere to go; reuse tactics that resonated before; keep showing up across email, social, and in-app; and signal active development constantly — even small changelog entries reassure customers you will be around, which builds retention and word of mouth. If the product repo is readable, the week's changelog, announcement drafts, and pages-to-update list can be generated straight from merged PRs — see [references/shipped-changes.md](references/shipped-changes.md).

## Launch checklist

### Pre-launch
- [ ] Landing page with a clear value proposition
- [ ] Email capture / waitlist signup
- [ ] Early-access list built
- [ ] Owned channels established (email, blog, community)
- [ ] Rented presence ready (social profiles optimised)
- [ ] Borrowed opportunities identified (podcasts, influencers)
- [ ] Product Hunt listing prepared, if using it
- [ ] Launch assets created (screenshots, demo video, GIFs)
- [ ] Onboarding flow ready
- [ ] Analytics and tracking in place
- [ ] Site QA done if the launch involves a new site, redesign, or migration (see [references/site-launch-qa.md](references/site-launch-qa.md))

### Launch day
- [ ] Announcement email sent to the list
- [ ] Blog post published
- [ ] Social posts scheduled and posted
- [ ] Product Hunt listing live, if using it
- [ ] In-app announcement for existing users
- [ ] Website banner or notification active
- [ ] Team ready to engage and respond
- [ ] Issues and feedback monitored

### Post-launch
- [ ] Onboarding email sequence active
- [ ] Engaged prospects followed up
- [ ] Roundup email carries the announcement
- [ ] Comparison pages published
- [ ] Interactive demo created
- [ ] Feedback gathered and acted on
- [ ] Next launch moment planned

## Questions to settle first

1. What is launching — a new product, a major feature, a minor update?
2. How large and engaged is the current audience?
3. Which owned channels exist, and at what size (email list, blog traffic, community)?
4. What is the timeline?
5. Has anything launched before, and what worked or did not?
6. Is Product Hunt in play, and how prepared is it?

## Related skills

- **marketing-ideas** — further launch tactics (#22 Product Hunt, #23 Early Access Referrals)
- **emails** — launch and onboarding sequences
- **cro** — optimising the launch landing page
- **marketing-psychology** — the psychology of waitlists and exclusivity
- **programmatic-seo** — the comparison pages used post-launch
- **sales-enablement** — launch collateral and enablement material

<!-- Plain markdown only; no scripts were copied or run. -->
