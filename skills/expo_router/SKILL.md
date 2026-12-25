---
name: expo-router
description: Navigation and routing with Expo Router — file-based routes, groups and dynamic routes, folder organization, Link with previews and context menus, native Stack, page titles, modals and form sheets, NativeTabs, headers and toolbars, and header search bars.
version: 1.0.1
license: MIT
metadata:
  opencode/autoinvoke: true
---

# Expo Router Navigation

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

This skill covers navigation and routing in Expo Router apps. Screen styling, colors, controls, media, and visual effects belong to `expo-native-ui`; motion and gestures belong to `expo-animation`.

## References

Consult as needed:

```
references/
  route-structure.md     Route conventions, dynamic routes, groups, folder organization
  tabs.md                NativeTabs, migration from JS tabs, iOS 26 features
  toolbar-and-headers.md Stack headers and toolbar buttons, menus, search (iOS only)
  form-sheet.md          Form sheets: configuration, footers, background interaction
  search.md              Search bar with headers, useSearch hook, filtering patterns
  zoom-transitions.md    Apple Zoom: fluid zoom transitions with Link.AppleZoom (iOS 18+)
```

## Code style

- File names in kebab-case, e.g. `comment-card.tsx`.
- When moving or restructuring navigation, delete the old route files.
- No special characters in file names.
- Configure path aliases in tsconfig.json and prefer aliases over relative imports, so refactors stay painless.

## Routes

Detailed conventions live in `./references/route-structure.md`. The essentials:

- Routes belong in the `app` directory.
- Never co-locate components, types, or utilities in the app directory — that's an anti-pattern.
- The app must always have a route matching "/"; it may sit inside a group route.

## Library preferences

- `Color` from `expo-router` for native semantic colors instead of raw `PlatformColor` — type-safe and auto-adapting to light/dark. See `expo-native-ui` for the full color palette pattern.
- On SDK 56+, never import from `@react-navigation/*` directly; use `expo-router/react-navigation` (which covers `@react-navigation/native`, `/core`, `/elements`, `/routers`).

## Behavior

- Prefer `Stack.SearchBar` when adding a search bar to a screen.

# Navigation

## Link

Navigate between routes with `<Link href="/path" />` from 'expo-router':

```tsx
import { Link } from 'expo-router';

// Basic link
<Link href="/path" />

// Wrapping a custom component
<Link href="/path" asChild>
  <Pressable>...</Pressable>
</Link>
```

Include a `<Link.Preview>` whenever possible, following iOS conventions, and add context menus and previews frequently — they make navigation feel native.

## Stack

- Always define stacks in `_layout.tsx` files.
- Use Stack from 'expo-router/stack' for native navigation stacks.

### Page title

Set it with `Stack.Title`:

```tsx
<Stack.Title>Home</Stack.Title>
```

## Context menus

Attach long-press context menus to Link components:

```tsx
import { Link } from "expo-router";

<Link href="/settings" asChild>
  <Link.Trigger>
    <Pressable>
      <Card />
    </Pressable>
  </Link.Trigger>
  <Link.Menu>
    <Link.MenuAction
      title="Share"
      icon="square.and.arrow.up"
      onPress={handleSharePress}
    />
    <Link.MenuAction
      title="Block"
      icon="nosign"
      destructive
      onPress={handleBlockPress}
    />
    <Link.Menu title="More" icon="ellipsis">
      <Link.MenuAction title="Copy" icon="doc.on.doc" onPress={() => {}} />
      <Link.MenuAction
        title="Delete"
        icon="trash"
        destructive
        onPress={() => {}}
      />
    </Link.Menu>
  </Link.Menu>
</Link>;
```

## Link previews

Use previews frequently to enrich navigation; they combine fine with context menus:

```tsx
<Link href="/settings">
  <Link.Trigger>
    <Pressable>
      <Card />
    </Pressable>
  </Link.Trigger>
  <Link.Preview />
</Link>
```

## Modal

Present a screen as a modal rather than building a custom modal component:

```tsx
<Stack.Screen name="modal" options={{ presentation: "modal" }} />
```

## Sheet

Present a screen as a dynamic form sheet:

```tsx
<Stack.Screen
  name="sheet"
  options={{
    presentation: "formSheet",
    sheetGrabberVisible: true,
    sheetAllowedDetents: [0.5, 1.0],
    contentStyle: { backgroundColor: "transparent" },
  }}
/>
```

`contentStyle: { backgroundColor: "transparent" }` gives the background a liquid-glass look on iOS 26+.

## A common route structure

Tabs at the root, a stack inside each tab:

```
app/
  _layout.tsx — <NativeTabs />
  (index,search)/
    _layout.tsx — <Stack />
    index.tsx — Main list
    search.tsx — Search view
```

```tsx
// app/_layout.tsx
import { NativeTabs } from "expo-router/unstable-native-tabs";
import { ThemeProvider, DarkTheme, DefaultTheme } from "expo-router/react-navigation";
import { useColorScheme } from "react-native";

export default function Layout() {
  const colorScheme = useColorScheme();
  return (
    <ThemeProvider value={colorScheme === "dark" ? DarkTheme : DefaultTheme}>
      <NativeTabs>
        <NativeTabs.Trigger name="(index)">
          <NativeTabs.Trigger.Icon sf="list.dash" md="list" />
          <NativeTabs.Trigger.Label>Items</NativeTabs.Trigger.Label>
        </NativeTabs.Trigger>
        <NativeTabs.Trigger name="(search)" role="search" />
      </NativeTabs>
    </ThemeProvider>
  );
}
```

A shared group route lets both tabs push common screens:

```tsx
// app/(index,search)/_layout.tsx
import { Stack } from "expo-router/stack";
import { colors } from "@/theme/colors";

export default function Layout({ segment }) {
  const screen = segment.match(/\((.*)\)/)?.[1]!;
  const titles: Record<string, string> = { index: "Items", search: "Search" };

  return (
    <Stack
      screenOptions={{
        headerTransparent: true,
        headerShadowVisible: false,
        headerLargeTitleShadowVisible: false,
        headerLargeStyle: { backgroundColor: "transparent" },
        headerTitleStyle: { color: colors.label },
        headerLargeTitleEnabled: true,
        headerBlurEffect: "none",
        headerBackButtonDisplayMode: "minimal",
      }}
    >
      <Stack.Screen name={screen} options={{ title: titles[screen] }} />
      <Stack.Screen name="i/[id]" options={{ headerLargeTitleEnabled: false }} />
    </Stack>
  );
}
```

Note the option name: `headerLargeTitleEnabled` is SDK 56+; older SDKs used `headerLargeTitle`, now deprecated upstream.

## Submitting feedback

Errors, misleading or outdated information in this skill should be reported so Expo can improve:

```bash
npx --yes @expo/agent-cli@latest feedback --category skills --subject "expo-router" "<actionable feedback>"
```

Submit only with something specific and actionable, with as much relevant context as possible. If an agent repeatedly fails at an Expo task or the user has to step in, send a brief report of the task, expected result, and what went wrong with `--category evals` and the relevant Expo package or command as `--subject`.
