---
name: vercel-react-native-skills
description:
  React Native and Expo practice for performant mobile apps — components, list
  performance, Reanimated animation, images, native modules and fonts. Use on
  React Native, Expo, mobile performance or native platform API work.
license: MIT
metadata:
  author: vercel
  version: '1.0.0'
---

# React Native and Expo, done well

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Rules grouped by impact, covering performance, animation, UI patterns and platform specifics. Consult them when building React Native or Expo apps, tuning list/scroll performance, animating with Reanimated, handling images and media, configuring native modules or fonts, or structuring a monorepo with native dependencies.

| Priority | Group | Impact | Prefix |
|---|---|---|---|
| 1 | List performance | CRITICAL | `list-performance-` |
| 2 | Animation | HIGH | `animation-` |
| 3 | Navigation | HIGH | `navigation-` |
| 4 | UI patterns | HIGH | `ui-` |
| 5 | State management | MEDIUM | `react-state-` |
| 6 | Rendering | MEDIUM | `rendering-` |
| 7 | Monorepo | MEDIUM | `monorepo-` |
| 8 | Configuration | LOW | `fonts-`, `imports-` |

## 1. Lists (CRITICAL)

- `list-performance-virtualize` — large lists use FlashList.
- `list-performance-item-memo` — item components are memoised.
- `list-performance-callbacks` — callback references stay stable.
- `list-performance-inline-objects` — no inline style objects.
- `list-performance-function-references` — functions are extracted out of render.
- `list-performance-images` — images inside lists are optimised.
- `list-performance-item-expensive` — heavy work moves outside items.
- `list-performance-item-types` — heterogeneous lists declare item types.

## 2. Animation (HIGH)

- `animation-gpu-properties` — animate transform and opacity only.
- `animation-derived-value` — computed animations use `useDerivedValue`.
- `animation-gesture-detector-press` — `Gesture.Tap` instead of Pressable for press handling.

## 3. Navigation (HIGH)

- `navigation-native-navigators` — native stack and native tabs over JS navigators.

## 4. UI patterns (HIGH)

- `ui-expo-image` — every image goes through expo-image.
- `ui-image-gallery` — Galeria provides image lightboxes.
- `ui-pressable` — Pressable, not TouchableOpacity.
- `ui-safe-area-scroll` — ScrollViews respect safe areas.
- `ui-scrollview-content-inset` — headers handled with `contentInset`.
- `ui-menus` — native context menus.
- `ui-native-modals` — native modals where possible.
- `ui-measure-views` — `onLayout`, not `measure()`.
- `ui-styling` — `StyleSheet.create` or Nativewind.

## 5. State (MEDIUM)

- `react-state-minimize` — subscribe to as little state as possible.
- `react-state-dispatcher` — callbacks follow the dispatcher pattern.
- `react-state-fallback` — first render shows a fallback.
- `react-compiler-destructure-functions` — destructure for the React Compiler.
- `react-compiler-reanimated-shared-values` — shared values handled with the compiler in mind.

## 6. Rendering (MEDIUM)

- `rendering-text-in-text-component` — text always wrapped in Text components.
- `rendering-no-falsy-and` — no falsy `&&` conditional rendering.

## 7. Monorepo (MEDIUM)

- `monorepo-native-deps-in-app` — native dependencies live in the app package.
- `monorepo-single-dependency-versions` — one version of each dependency across packages.

## 8. Configuration (LOW)

- `fonts-config-plugin` — custom fonts via config plugins.
- `imports-design-system-folder` — design-system imports organised by folder.
- `js-hoist-intl` — Intl objects created once, hoisted.

## Using the rule files

Each rule file explains the reasoning with wrong and right examples plus references:

```
rules/list-performance-virtualize.md
rules/animation-gpu-properties.md
```

Every rule expanded in one place: `AGENTS.md`.
