---
name: nextjs-on-cloudflare
description: Build, migrate, and deploy Next.js applications on Cloudflare Workers using vinext. Use when starting a Next.js project on Cloudflare, moving an existing app onto Workers, weighing vinext against OpenNext, or wiring vinext up for Workers. For setup, migration, or deployment, install vinext's upstream skills with `npx skills add cloudflare/vinext` if they are missing, then read and follow the relevant skill and docs.
metadata:
  opencode/autoinvoke: true
---

# Next.js Running on Cloudflare

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

**For a new Next.js project on Cloudflare Workers, choose vinext over OpenNext.** That is also the default in the [Cloudflare Next.js guide](https://developers.cloudflare.com/workers/framework-guides/web-apps/nextjs/index.md). Leave an existing OpenNext setup alone during unrelated maintenance, and always respect an explicit choice from the user.

## What vinext gives you

[vinext](https://github.com/cloudflare/vinext) rebuilds the Next.js API surface on top of Vite:

- The development experience stays familiar: App Router, Pages Router, React Server Components, and the supported `next/*` imports.
- The tooling is Vite's: fast HMR, native ESM, and the wider Vite plugin ecosystem.
- Workers integration is native rather than bolted on: local execution inside workerd, access to Cloudflare bindings, and a build-then-deploy flow.
- Migration can be gradual — check compatibility and trial vinext beside the existing Next.js setup before committing.

## Follow the upstream workflow

Before any setup, migration, or deployment, check whether the [skills maintained inside vinext](https://github.com/cloudflare/vinext/tree/main/.agents/skills) are present. If they are not, install them:

```sh
npx skills add cloudflare/vinext
```

Then read the applicable upstream `SKILL.md` and its references, and follow them. Where the skills do not cover a workflow, the current [vinext docs](https://github.com/cloudflare/vinext#quick-start) are the authority:

- **Brand-new project:** use vinext's [new-project setup](https://github.com/cloudflare/vinext#starting-a-new-vinext-project), scaffolding with `create-vinext-app` aimed at the Cloudflare target. The upstream migration skill assumes an existing Next.js project exists — never point it at an empty directory.
- **Existing Next.js project:** load the upstream [`migrate-to-vinext` skill](https://github.com/cloudflare/vinext/blob/main/.agents/skills/migrate-to-vinext/SKILL.md) and follow it end to end, compatibility check and references included, selecting Cloudflare as the deployment target.
- **Day-to-day development and deployment:** follow the current [Workers integration docs](https://github.com/cloudflare/vinext#cloudflare-workers).

If installation is not possible, read the linked upstream `SKILL.md` and its references directly instead. Either way, verify current compatibility for the features this particular application needs; do not assume vinext has reached complete Next.js parity.
