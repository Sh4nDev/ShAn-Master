---
name: typescript-advanced-types
description: Advanced TypeScript type machinery — generics, conditional and mapped types, template literal types and utility types — for type-safe libraries, API clients, forms, config and state. Use when the type logic itself is the hard part.
metadata:
  opencode/autoinvoke: true
---

# Working the TypeScript type system hard

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Reach for this material when building type-safe libraries or frameworks, reusable generic components, inference-heavy helpers, typed API clients, form validation, strongly typed configuration, typed state management, or when migrating a JavaScript codebase to TypeScript.

## Generics: reuse without losing the type

A type parameter lets one implementation serve many shapes while the checker still knows exactly what went in and what comes out.

```typescript
function identity<T>(value: T): T {
  return value;
}

const num = identity<number>(42); // number
const str = identity<string>("hello"); // string
const auto = identity(true); // inferred boolean
```

Constrain the parameter when the body needs certain members:

```typescript
interface HasLength {
  length: number;
}

function logLength<T extends HasLength>(item: T): T {
  console.log(item.length);
  return item;
}

logLength("hello"); // string has length
logLength([1, 2, 3]); // array has length
logLength({ length: 10 }); // plain object with length
// logLength(42); // rejected: number has no length
```

Several parameters can combine, for example merging two objects into an intersection:

```typescript
function merge<T, U>(obj1: T, obj2: U): T & U {
  return { ...obj1, ...obj2 };
}

const merged = merge({ name: "John" }, { age: 30 });
// { name: string } & { age: number }
```

## Conditional types: branching at the type level

`T extends X ? A : B` picks a type based on a test, which enables real type-level logic:

```typescript
type IsString<T> = T extends string ? true : false;

type A = IsString<string>; // true
type B = IsString<number>; // false
```

`infer` pulls a piece out of a matched shape — here, a function's return type:

```typescript
type ReturnType<T> = T extends (...args: any[]) => infer R ? R : never;

function getUser() {
  return { id: 1, name: "John" };
}

type User = ReturnType<typeof getUser>;
// { id: number; name: string }
```

When the checked type is a naked type parameter, conditionals distribute over unions, applying to each member separately:

```typescript
type ToArray<T> = T extends any ? T[] : never;

type StrOrNumArray = ToArray<string | number>;
// string[] | number[]
```

Conditions nest into a decision chain:

```typescript
type TypeName<T> = T extends string
  ? "string"
  : T extends number
    ? "number"
    : T extends boolean
      ? "boolean"
      : T extends undefined
        ? "undefined"
        : T extends Function
          ? "function"
          : "object";

type T1 = TypeName<string>; // "string"
type T2 = TypeName<() => void>; // "function"
```

## Mapped types: transforming every property

Iterating `keyof T` builds a new object type property by property. Adding `readonly`:

```typescript
type Readonly<T> = {
  readonly [P in keyof T]: T[P];
};

interface User {
  id: number;
  name: string;
}

type ReadonlyUser = Readonly<User>;
// { readonly id: number; readonly name: string }
```

Adding optionality works the same way:

```typescript
type Partial<T> = {
  [P in keyof T]?: T[P];
};

type PartialUser = Partial<User>;
// { id?: number; name?: string }
```

Keys can be renamed with `as`, combined here with a template literal to synthesise getter names:

```typescript
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

interface Person {
  name: string;
  age: number;
}

type PersonGetters = Getters<Person>;
// { getName: () => string; getAge: () => number }
```

Mapping a key to `never` drops it, which filters properties by value type:

```typescript
type PickByType<T, U> = {
  [K in keyof T as T[K] extends U ? K : never]: T[K];
};

interface Mixed {
  id: number;
  name: string;
  age: number;
  active: boolean;
}

type OnlyNumbers = PickByType<Mixed, number>;
// { id: number; age: number }
```

## Template literal types: patterns inside strings

String literal unions can be composed and transformed:

```typescript
type EventName = "click" | "focus" | "blur";
type EventHandler = `on${Capitalize<EventName>}`;
// "onClick" | "onFocus" | "onBlur"
```

The intrinsic string helpers:

```typescript
type UppercaseGreeting = Uppercase<"hello">; // "HELLO"
type LowercaseGreeting = Lowercase<"HELLO">; // "hello"
type CapitalizedName = Capitalize<"john">; // "John"
type UncapitalizedName = Uncapitalize<"John">; // "john"
```

Recursion over nested objects yields dotted paths:

```typescript
type Path<T> = T extends object
  ? {
      [K in keyof T]: K extends string ? `${K}` | `${K}.${Path<T[K]>}` : never;
    }[keyof T]
  : never;

interface Config {
  server: { host: string; port: number };
  database: { url: string };
}

type ConfigPath = Path<Config>;
// "server" | "database" | "server.host" | "server.port" | "database.url"
```

## Built-in utility types worth knowing

```typescript
type PartialUser = Partial<User>; // every property optional
type RequiredUser = Required<PartialUser>; // every property required again
type ReadonlyUser = Readonly<User>; // every property readonly
type UserName = Pick<User, "name" | "email">; // keep listed keys
type UserWithoutPassword = Omit<User, "password">; // drop listed keys
type T1 = Exclude<"a" | "b" | "c", "a">; // "b" | "c"
type T2 = Extract<"a" | "b" | "c", "a" | "b">; // "a" | "b"
type T3 = NonNullable<string | null | undefined>; // string
type PageInfo = Record<"home" | "about", { title: string }>; // keyed map
```

## Going deeper

Longer worked patterns (the `## Advanced Patterns` material) live in `references/details.md`; open that file when this summary is not enough.

## Habits that keep types honest

- Reach for `unknown`, not `any`, so callers must narrow before use.
- `interface` suits object shapes and gives clearer errors; `type` suits unions and computed types.
- Let inference work where it can instead of annotating everything.
- Factor repeated type logic into named helper types.
- `as const` preserves literal types.
- Prefer type guards over assertions (`as`).
- Document genuinely complex types with JSDoc.
- Turn on strict mode, all of it.
- Write type-level tests for tricky utilities.

## Testing types themselves

Equality can be asserted at compile time:

```typescript
type AssertEqual<T, U> = [T] extends [U]
  ? [U] extends [T]
    ? true
    : false
  : false;

type Test1 = AssertEqual<string, string>; // true
type Test2 = AssertEqual<string, number>; // false
type Test3 = AssertEqual<string | number, string>; // false

type ExpectError<T extends never> = T;
type ShouldError = ExpectError<AssertEqual<string, number>>;
```

## Traps

- Leaning on `any` quietly switches the checker off.
- Ignoring strict null checks invites runtime crashes.
- Over-engineered types slow compilation and baffle readers.
- Skipping discriminated unions loses free narrowing.
- Missing `readonly` permits accidental mutation.
- Circular references can break the compiler.
- Edge cases (empty arrays, null) get forgotten.

## Keeping compile times sane

Avoid deeply nested conditionals, keep types as simple as the problem allows, cache expensive computations in named aliases, cap recursion depth, and consider skipping type checking in production builds where the pipeline allows it.
