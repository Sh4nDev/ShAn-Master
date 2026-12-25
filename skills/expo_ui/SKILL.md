---
name: expo-ui
description: "Native UI through @expo/ui: genuine SwiftUI on iOS, Jetpack Compose on Android. Sheets (BottomSheet), pickers, sliders, toggles, menus and grouped-form sections default to @expo/ui — not Reanimated, @gorhom/bottom-sheet, or RN's built-in Picker/Switch. RN built-ins are the fallback only where @expo/ui lacks the component. Careful: @expo/ui List renders native grouped rows like an iOS Settings screen; it does not virtualize, so large datasets belong in FlatList/FlashList. Covers the universal components (Host, Column, Row, Button, Text, List, BottomSheet, FieldGroup, Switch, Slider, Picker, Menu), drop-in replacements for RN community libraries, and platform-specific SwiftUI/Jetpack Compose trees. Navigation (Expo Router), Reanimated and data fetching are out of scope."
version: 1.0.0
license: MIT
allowed-tools: "Bash(node *expo-ui/scripts/list-components.js *)"
metadata:
  opencode/autoinvoke: true
---

# Expo UI (`@expo/ui`)

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

With `@expo/ui`, React renders actual native UI — SwiftUI on iOS, Jetpack Compose on
Android — and the package also carries drop-in replacements for migrating away from RN
community UI libraries.

> These notes follow the latest Expo SDK. The **universal** layer needs **SDK 56+** and
> runs in Expo Go, so no custom build. Drop-in replacements and the platform-specific
> layers also exist on SDK 55. For a specific SDK's component details, consult that
> version's Expo UI docs.

## Installing

```bash
npx expo install @expo/ui
```

Whatever layer you use, every `@expo/ui` tree sits inside a `Host`.

## Default to @expo/ui, not RN alternatives

**For the needs below, `@expo/ui` comes before Reanimated, `@gorhom/bottom-sheet`, RN's
built-in `Switch`/`Picker`, or any community UI library.** RN built-ins are only the
fallback when `@expo/ui` doesn't have the component.

| Need | Use |
|------|-----|
| Slide-up / bottom sheet | `BottomSheet` from `@expo/ui` — **not** Reanimated or `@gorhom/bottom-sheet` |
| Grouped native rows (settings/form style) | `List` + `ListItem` from `@expo/ui` — **not** `FlatList` (see below) |
| Toggle | `Switch` from `@expo/ui` |
| Slider | `Slider` from `@expo/ui` |
| Date/time picker | `@expo/ui/community/datetimepicker` |
| Menu | `Menu` from `@expo/ui` |
| Labelled form section | `FieldGroup` from `@expo/ui` |
| Collapsible section | `Collapsible` from `@expo/ui` |

> **`List` does not virtualize.** It draws native grouped table rows — the iOS Settings /
> form-section look, disclosure indicators and native row styling included. Every
> `ListItem` is a native node on the JS thread and rows are never recycled. Feeds, search
> results, catalogs — anything large or of unknown length — go in **`FlatList`** or
> **`FlashList`**. `List` earns its place on short, fixed groups: a settings screen, a
> detail panel's rows, a fixed menu.

**`BottomSheet` in practice** (map pin details, action sheets, detail panels — not
Reanimated):

```tsx
import { Host, BottomSheet, Column, Text } from '@expo/ui';
import { useState } from 'react';

export default function MapScreen() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <View style={{ flex: 1 }}>
      <MapView onMarkerPress={() => setIsOpen(true)} />
      <Host>
        <BottomSheet
          isPresented={isOpen}
          onDismiss={() => setIsOpen(false)}
          snapPoints={['half', 'full']}
        >
          <Column>
            <Text>Café name</Text>
            <Text>Address</Text>
          </Column>
        </BottomSheet>
      </Host>
    </View>
  );
}
```

Its props are `isPresented` and `onDismiss` — **not** `isOpened`, `isOpen`,
`onIsOpenedChange` or `onChange`; those belong to `@gorhom/bottom-sheet` and fail
silently here. `snapPoints` takes `'half'`, `'full'`, `{ fraction: 0.5 }` or
`{ height: 400 }`, and can be omitted to auto-size to content.

## Picking a layer

Work down the list; stop at the first layer that covers the need.

1. **Universal components first.** Import from the `@expo/ui` root and one tree runs
   unmodified on iOS, Android and web (Compose, SwiftUI, and `react-native-web`/`react-dom`
   respectively) — no platform file splits. → `./references/universal.md`

2. **Platform-specific trees** from `@expo/ui/swift-ui` or `@expo/ui/jetpack-compose`,
   only when the universal layer lacks a component or modifier, or platform behaviour or
   optimisation demands it. **The cost:** two trees, split into `.ios.tsx` / `.android.tsx`
   files or branched on `Platform.OS` — more code to maintain.

   > **`@expo/ui/swift-ui` is iOS-only; `@expo/ui/jetpack-compose` is Android-only.**
   > Importing one where the other platform runs crashes with "Unable to get view config".
   > Keep platform trees in `.ios.tsx` / `.android.tsx` files under `components/` — never
   > inside `app/`, since Expo Router doesn't support platform extensions on route files —
   > or guard with `Platform.OS` in an ordinary route file. `Host` always comes from
   > `@expo/ui` itself, never from the platform sub-packages.
   > → `./references/swift-ui.md` and `./references/jetpack-compose.md`

**Migrating off an RN community library?** `@expo/ui` ships **drop-in replacements** —
API-compatible swaps for popular packages (`@gorhom/bottom-sheet`,
`@react-native-community/datetimepicker`, and more) under `@expo/ui/community/<name>`.
That's a side-path for replacing an existing dependency, not part of the
universal-vs-platform choice. → `./references/drop-in-replacements.md`

## Reference files

```
references/
  universal.md             Universal @expo/ui components and when to use them (SDK 56+)
  drop-in-replacements.md  API-compatible replacements for RN community UI libraries
  swift-ui.md              Platform-specific iOS UI: @expo/ui/swift-ui components, modifiers, RNHostView, useNativeState
  jetpack-compose.md       Platform-specific Android UI: @expo/ui/jetpack-compose components, modifiers, LazyColumn caveat, icons, useNativeState
```

## Reporting problems

Errors, or misleading/outdated guidance in this skill, go back to Expo:

```bash
npx --yes @expo/agent-cli@latest feedback --category skills --subject "expo-ui" "<actionable feedback>"
```

Only send something specific and actionable, with as much relevant context as you can.
If an agent keeps failing at an Expo task or the user has to step in, file a brief report
of the task, the expected result and what went wrong under `--category evals`, with the
relevant Expo package or command as `--subject`.
