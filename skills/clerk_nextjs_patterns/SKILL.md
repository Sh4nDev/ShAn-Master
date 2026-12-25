---
name: clerk-nextjs-patterns
description: Advanced Clerk patterns in Next.js — middleware, Server Actions, and caching auth data.
license: MIT
allowed-tools: WebFetch
compatibility: Requires NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY and CLERK_SECRET_KEY. For manual JWT verification (standalone API servers without Clerk middleware), additionally requires CLERK_JWT_KEY or CLERK_PEM_PUBLIC_KEY.
metadata:
  opencode/autoinvoke: true
  author: clerk
  version: 2.2.0
---

# Clerk patterns for Next.js

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

> **Version**: read the SDK version from `package.json` — the `clerk`
> skill holds the version table. Core 2 differences appear inline as
> `> **Core 2 ONLY (skip if current SDK):**` callouts.

Basic setup lives in the `clerk-setup` skill.

> **Protecting routes:** call `await auth.protect()` inside each page,
> Route Handler and Server Function, and leave `clerkMiddleware()`
> bare. `createRouteMatcher` is deprecated in `@clerk/nextjs` 7 and
> disappears in the next major version, so do not add it. Where a
> project already uses it, leave it working and point the user at the
> [migration guide](https://clerk.com/docs/guides/development/upgrading/upgrade-guides/migrate-from-create-route-matcher).

## Finding the right reference

| Need | Reference |
|---|---|
| Server versus client auth (`auth()` vs hooks) | references/server-vs-client.md |
| Protecting routes (a check in each page, handler and Server Function) | references/middleware-strategies.md |
| Protecting Server Actions | references/server-actions.md |
| API route auth (401 vs 403) | references/api-routes.md |
| Caching auth data per user | references/caching-auth.md |

## References

| Reference | Covers |
|---|---|
| `references/server-vs-client.md` | `await auth()` versus hooks |
| `references/middleware-strategies.md` | `auth.protect()` in each resource, bare `clerkMiddleware()` in `proxy.ts` (Next.js <=15: `middleware.ts`) |
| `references/server-actions.md` | Protecting mutations |
| `references/api-routes.md` | 401 versus 403 |
| `references/caching-auth.md` | User-scoped caching |

## The mental model

Server and client use different auth APIs:

- **Server**: `await auth()` from `@clerk/nextjs/server` — async, note
  the await
- **Client**: the `useAuth()` hook from `@clerk/nextjs` — synchronous

Never cross them: Server Components take the server imports, Client
Components take hooks.

What `auth()` gives you:

- `isAuthenticated` — a boolean, replacing the old `!!userId` idiom
- `sessionStatus` — `'active'` or `'pending'`, for spotting incomplete
  session tasks
- `userId`, `orgId`, `orgSlug`, `has()`, `protect()` — unchanged

> **Core 2 ONLY (skip if current SDK):** `isAuthenticated` and
> `sessionStatus` do not exist. Test `!!userId` instead.

## The smallest useful pattern

```typescript
// Server Component
import { auth } from '@clerk/nextjs/server'

export default async function Page() {
  const { isAuthenticated, userId } = await auth()  // the await is mandatory
  if (!isAuthenticated) return <p>Not signed in</p>
  return <p>Hello {userId}</p>
}
```

> **Core 2 ONLY (skip if current SDK):** no `isAuthenticated`; write
> `if (!userId)` instead.

### Conditional rendering with `<Show>`

On the client, `<Show>` gates rendering on auth state and covers both
authentication and authorization — feature, plan, role, permission — in
one component.

**Authentication:**

```tsx
import { Show } from '@clerk/nextjs'

<Show when="signed-in" fallback={<p>Please sign in</p>}>
  <Dashboard />
</Show>
```

**Authorization (B2B):**

```tsx
// By feature (preferred — features can move between plans with no redeploy)
<Show when={{ feature: 'analytics' }} fallback={<UpgradePrompt />}>
  <AnalyticsDashboard />
</Show>

// By permission (preferred over role for granular access)
<Show when={{ permission: 'org:invoices:create' }}>
  <NewInvoiceButton />
</Show>

// By plan (tier-level gating)
<Show when={{ plan: 'pro' }}>
  <ProFeatures />
</Show>

// By role (sparingly — permission is usually better)
<Show when={{ role: 'org:admin' }}>
  <AdminPanel />
</Show>
```

**A callback for compound logic:**

```tsx
<Show when={(has) => has({ role: 'org:admin' }) || has({ role: 'org:billing_manager' })}>
  <BillingActions />
</Show>
```

> **Core 2 ONLY (skip if current SDK):** `<Show>` does not exist. Use
> `<SignedIn>` and `<SignedOut>` for authentication, and `<Protect>`
> with the same prop names (`role`, `permission`, `condition`) for
> authorization. Feature- and plan-based variants need Core 3. The
> `clerk-custom-ui` skill's `core-3/show-component.md` has the full
> migration table.

## Pitfalls that keep recurring

| Symptom | Cause | Fix |
|---|---|---|
| `undefined` userId in a Server Component | Missing `await` | `await auth()`, not `auth()` |
| Auth dead on API routes | Matcher missing | Add `'/(api|trpc)(.*)'` to `proxy.ts` (Next.js <=15: `middleware.ts`) |
| Cache hands back another user's data | No userId in the key | Include `userId` in the `unstable_cache` key |
| Mutations slip past auth | Unprotected Server Action | Check `auth()` at the top of the action |
| Signed-out request to a protected page returns 200, not 307 | Redirect fired after streaming began (e.g. under a `loading.tsx`) | Confirm the body redirects to sign-in and leaks no protected data; keep the check in the page |
| Wrong HTTP error code | 401 and 403 confused | 401 = not signed in, 403 = signed in without permission |

## Session tokens and custom JWTs

### `getToken()` for external APIs

JWT templates defined in the Clerk dashboard let you pass a custom JWT
to third-party services such as Hasura or Supabase.

**On the server (Server Component or Route Handler):**

```typescript
import { auth } from '@clerk/nextjs/server'

export default async function Page() {
  const { getToken } = await auth()
  const token = await getToken({ template: 'hasura' })
  if (!token) return <p>Not authenticated</p>

  const res = await fetch('https://api.example.com/graphql', {
    headers: { Authorization: `Bearer ${token}` },
  })
  const data = await res.json()
  return <pre>{JSON.stringify(data)}</pre>
}
```

**On the client (Client Component):**

```typescript
'use client'
import { useAuth } from '@clerk/nextjs'

export function DataFetcher() {
  const { getToken } = useAuth()

  async function fetchData() {
    const token = await getToken({ template: 'supabase' })
    if (!token) return

    const res = await fetch('https://api.example.com/data', {
      headers: { Authorization: `Bearer ${token}` },
    })
    return res.json()
  }

  return <button onClick={fetchData}>Fetch</button>
}
```

Signed out, `getToken()` returns `null` — always check before using it.

### `useSession()` for session data

Session metadata in client components:

```typescript
'use client'
import { useSession } from '@clerk/nextjs'

export function SessionInfo() {
  const { session } = useSession()
  if (!session) return null

  return (
    <p>
      Session {session.id} — last active: {session.lastActiveAt.toISOString()}
    </p>
  )
}
```

### Verifying JWTs by hand (no Clerk middleware)

For standalone API servers receiving Clerk session tokens via the
`Authorization` header, or the `__session` cookie same-origin.

**With `verifyToken` from `@clerk/backend`** (recommended):

```typescript
import { verifyToken } from '@clerk/backend'

const token = req.headers.authorization?.replace('Bearer ', '')
if (!token) return res.status(401).json({ error: 'No token' })

try {
  const claims = await verifyToken(token, {
    jwtKey: process.env.CLERK_JWT_KEY,
  })
  // claims.sub = userId
} catch {
  return res.status(401).json({ error: 'Invalid token' })
}
```

**With `jsonwebtoken`**, when `@clerk/backend` is not an option:

```typescript
import jwt from 'jsonwebtoken'

const publicKey = process.env.CLERK_PEM_PUBLIC_KEY!.replace(/\\n/g, '\n')
const token = req.headers.authorization?.replace('Bearer ', '')
if (!token) return res.status(401).json({ error: 'No token' })

try {
  const claims = jwt.verify(token, publicKey, { algorithms: ['RS256'] }) as jwt.JwtPayload
  // exp and nbf are checked by jsonwebtoken automatically; verify azp yourself if needed
  // claims.sub = userId
} catch {
  return res.status(401).json({ error: 'Invalid or expired token' })
}
```

Where tokens arrive from:

- **Same-origin requests**: the `__session` cookie Clerk sets
  automatically
- **Cross-origin, mobile, API-to-API**: an
  `Authorization: Bearer <token>` header

> **CRITICAL**: always check the `exp` and `nbf` claims.
> `verifyToken` from `@clerk/backend` does this for you; with raw
> `jsonwebtoken`, keep `ignoreExpiration: false` (the default) and
> `clockTolerance` minimal.

## See also

- `clerk-setup` — installing Clerk initially
- `clerk-orgs` — B2B patterns: active org, role/permission gating
- `clerk-billing` — plan and feature entitlements through `has()`
- `clerk-webhooks` — syncing user/org events into your database
- `clerk-custom-ui` — theming and customising the built-in components

## Docs

[Next.js SDK](https://clerk.com/docs/reference/nextjs/overview)
