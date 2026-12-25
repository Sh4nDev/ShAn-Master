---
name: migrate-to-shoehorn
description: Replace `as` type assertions in test files with @total-typescript/shoehorn. Use when shoehorn is mentioned, when `as` in tests needs removing, or when partial test fixtures are required.
---

# Moving Tests to Shoehorn

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## The point of shoehorn

Tests often need only a slice of a large object. `shoehorn` lets you hand over that slice while TypeScript stays satisfied, replacing `as` assertions with alternatives the compiler actually checks.

**Tests only.** Shoehorn has no place in production code.

What is wrong with `as` in tests:

- People are trained to avoid it, so it reads as a smell.
- You must spell out the target type yourself every time.
- Deliberately wrong data forces the ugly double assertion, `as unknown as Type`.

## Installing

```bash
npm i @total-typescript/shoehorn
```

## The three conversions

### A big object where only a few fields matter

Before:

```ts
type Request = {
  body: { id: string };
  headers: Record<string, string>;
  cookies: Record<string, string>;
  // ...20 more properties
};

it("gets user by id", () => {
  // Only body.id matters, yet the whole Request must be faked
  getUser({
    body: { id: "123" },
    headers: {},
    cookies: {},
    // ...fake all 20 properties
  });
});
```

After:

```ts
import { fromPartial } from "@total-typescript/shoehorn";

it("gets user by id", () => {
  getUser(
    fromPartial({
      body: { id: "123" },
    }),
  );
});
```

### `as Type` becomes `fromPartial()`

Before:

```ts
getUser({ body: { id: "123" } } as Request);
```

After:

```ts
import { fromPartial } from "@total-typescript/shoehorn";

getUser(fromPartial({ body: { id: "123" } }));
```

### `as unknown as Type` becomes `fromAny()`

Before:

```ts
getUser({ body: { id: 123 } } as unknown as Request); // wrong type on purpose
```

After:

```ts
import { fromAny } from "@total-typescript/shoehorn";

getUser(fromAny({ body: { id: 123 } }));
```

## Choosing between them

| Function        | Reach for it when                                          |
| --------------- | ---------------------------------------------------------- |
| `fromPartial()` | The data is partial but everything present type-checks     |
| `fromAny()`     | The data is intentionally wrong (autocomplete still works) |
| `fromExact()`   | You want the full object forced, to relax to fromPartial later |

## Running the migration

1. **Ask first.** Find out from the user:
   - Which test files have `as` assertions causing trouble?
   - Are large objects involved where only some properties matter?
   - Is intentionally wrong data needed for error-path tests?

2. **Install, then convert:**
   - [ ] Install: `npm i @total-typescript/shoehorn`
   - [ ] Locate assertions: `grep -r " as [A-Z]" --include="*.test.ts" --include="*.spec.ts"`
   - [ ] Turn each `as Type` into `fromPartial()`
   - [ ] Turn each `as unknown as Type` into `fromAny()`
   - [ ] Add the imports from `@total-typescript/shoehorn`
   - [ ] Run the type check to confirm everything still passes
