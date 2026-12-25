---
name: clerk
description: Router for Clerk authentication work. Use when someone asks about Clerk CLI operations, adding authentication, setting Clerk up, custom sign-in flows, Swift or native iOS auth, native Android auth, Next.js, React, Vue, Nuxt, Astro, TanStack Start, Expo, React Router or Chrome Extension patterns, organizations, billing, subscriptions, payments, pricing, plans, seat-based pricing, feature entitlements, syncing users, testing, impersonating a user, or testing webhooks locally. It sends the task to the specific skill that covers it.
license: MIT
metadata:
  opencode/autoinvoke: true
  version: 2.0.0
---

# Routing Clerk questions to the right skill

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## First, which SDK version?

The Clerk SDK version in `package.json` decides which patterns apply:

| Package | Core 2 (LTS until Jan 2027) | Current |
|---|---|---|
| `@clerk/nextjs` | v5–v6 | v7+ |
| `@clerk/react` or `@clerk/clerk-react` | v5–v6 | v7+ |
| `@clerk/expo` or `@clerk/clerk-expo` | v1–v2 | v3+ |
| `@clerk/react-router` | v1–v2 | v3+ |
| `@clerk/tanstack-react-start` | < v0.26.0 | v0.26.0+ |

When the version is unclear, or the project is brand new, **assume
current**. Core 2 packages carry the `clerk-` prefix
(`@clerk/clerk-react`, `@clerk/clerk-expo`); current ones drop it
(`@clerk/react`, `@clerk/expo`).

Every skill targets the current SDK. Where Core 2 behaves differently,
an inline callout says so:
`> **Core 2 ONLY (skip if current SDK):**`. The one exception is
`clerk-custom-ui`, whose custom-flow hooks differ so completely between
versions that it keeps separate `core-2/` and `core-3/` directories.

## Routing by task

**Getting Clerk into a project** → `clerk-setup`
- Detecting the framework and running the quickstart
- Environment setup, API keys, temporary dev keys through `clerk init`
- Migrating away from another auth provider
- Native iOS and macOS apps in Xcode, via the iOS setup prompt

**Running Clerk from the CLI** → `clerk-cli`
- Auth, linking, `doctor`, pulling environments
- Managing users, orgs, sessions, apps and instances
- Impersonating a user (`clerk impersonate`) and testing webhooks
  locally (`clerk webhooks listen`)
- Feature toggles (`clerk enable orgs`, `clerk enable billing`)
- Backend, Platform and Frontend API calls through `clerk api`
- Deploy handoff and checking deploy status

**Hand-built sign-in/sign-up UI** → `clerk-custom-ui`
- Custom auth flows on the `useSignIn` / `useSignUp` hooks
- Appearance and styling: themes, colours, layout
- The `<Show>` component for conditional rendering

**Deeper Next.js work** → `clerk-nextjs-patterns`
- Server versus Client auth APIs
- Middleware strategies
- Server Actions and caching
- Protecting API routes

**React** → `clerk-react-patterns`
- Hooks (`useAuth`, `useUser`, `useClerk`)
- Protected routes and auth guards
- Router integration

**React Router** → `clerk-react-router-patterns`
- Loaders and actions with auth
- Route protection
- SSR auth

**Vue** → `clerk-vue-patterns`
- Composables (`useAuth`, `useUser`, `useClerk`)
- Vue Router guards
- Pinia auth store integration

**Nuxt** → `clerk-nuxt-patterns`
- Server middleware auth
- SSR auth through composables
- Server API routes

**Astro** → `clerk-astro-patterns`
- SSR auth pages
- Island components with React
- Middleware and API routes

**TanStack Start** → `clerk-tanstack-patterns`
- Server functions with auth
- Route protection through loaders
- Vite plugin and request middleware setup

**Expo / React Native** → `clerk-expo`
- Prebuilt native components (AuthView, UserButton)
- Custom flows: email, password, SMS/phone OTP, MFA
- OAuth/SSO plus native Google/Apple sign-in
- Expo Router protected routes, token storage, push notifications

**Chrome extensions** → `clerk-chrome-extension-patterns`
- Auth in background scripts
- Popup auth flows
- Content scripts with a sync host

**B2B and organizations** → `clerk-orgs`
- Multi-tenant apps
- Organization slugs in URLs
- Roles, permissions, RBAC
- Managing members

**Billing and subscriptions** → `clerk-billing`
- The `<PricingTable />` component
- Gating plans and features with `has()`
- Seat-based B2B billing alongside organizations
- Subscription lifecycle webhooks
- Free trials and invoicing

**Webhooks** → `clerk-webhooks`
- Real-time events
- Syncing data
- Notifications and integrations

**End-to-end testing** → `clerk-testing`
- Playwright/Cypress setup
- Testing auth flows
- Test utilities

**Swift / native iOS** → `clerk-swift`
- Sign-in UI in native iOS and macOS Swift/SwiftUI projects
- ClerkKitUI prebuilt views and custom ClerkKit flows
- Patterns drawn from the `clerk-ios` source
- No Clerk setup yet? Do that first through `clerk-setup`

**Native Android** → `clerk-android`
- Kotlin and Jetpack Compose projects
- Implementation guidance for `clerk-android-api` and
  `clerk-android-ui`
- Patterns drawn from the `clerk-android` source
- Not for Expo or React Native projects

**Backend REST API** → `clerk-backend-api`
- Browsing API tags and endpoints
- Inspecting endpoint schemas
- Executing API requests with scope enforcement

## Jump straight there

Knowing the task means going directly to:

- `/clerk-setup` — framework setup
- `/clerk-cli` — CLI operations and resource management
- `/clerk-custom-ui` — custom flows and appearance
- `/clerk-nextjs-patterns` — Next.js patterns
- `/clerk-react-patterns` — React patterns
- `/clerk-react-router-patterns` — React Router patterns
- `/clerk-vue-patterns` — Vue patterns
- `/clerk-nuxt-patterns` — Nuxt patterns
- `/clerk-astro-patterns` — Astro patterns
- `/clerk-tanstack-patterns` — TanStack Start patterns
- `/clerk-expo` — Expo / React Native
- `/clerk-chrome-extension-patterns` — Chrome Extension patterns
- `/clerk-orgs` — organizations
- `/clerk-billing` — billing and subscriptions
- `/clerk-webhooks` — webhooks
- `/clerk-testing` — testing
- `/clerk-swift` — Swift/native iOS and macOS UI
- `/clerk-android` — native Android
- `/clerk-backend-api` — Backend REST API

Or describe the need and get pointed at the right one.
