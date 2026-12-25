---
name: vercel-react-native-skills
description:
  Best practice for React Native and Expo apps that need to stay fast. Use it
  while building components, tuning list performance, wiring animations, or
  touching native modules. Relevant to React Native, Expo, mobile
  performance, and native platform APIs.
license: MIT
metadata:
  author: vercel
  version: '1.0.0'
---

# React Native and Expo, Done Well

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

A rule set for React Native and Expo covering performance, animation, interface patterns, and platform-specific tuning, ordered so the biggest wins come first.

## When this applies

- Building React Native or Expo applications
- Making lists and scrolling perform
- Animating with Reanimated
- Handling images and other media
- Configuring native modules or fonts
- Laying out a monorepo that carries native dependencies

## Categories by priority

| Priority | Category         | Impact   | Prefix               |
| -------- | ---------------- | -------- | -------------------- |
| 1        | List Performance | CRITICAL | `list-performance-`  |
| 2        | Animation        | HIGH     | `animation-`         |
| 3        | Navigation       | HIGH     | `navigation-`        |
| 4        | UI Patterns      | HIGH     | `ui-`                |
| 5        | State Management | MEDIUM   | `react-state-`       |
| 6        | Rendering        | MEDIUM   | `rendering-`         |
| 7        | Monorepo         | MEDIUM   | `monorepo-`          |
| 8        | Configuration    | LOW      | `fonts-`, `imports-` |

## Rule index

### 1. Lists (CRITICAL)

- `list-performance-virtualize` — virtualise large lists with FlashList
- `list-performance-item-memo` — memoise the item components
- `list-performance-callbacks` — keep callback references stable
- `list-performance-inline-objects` — avoid inline style objects in items
- `list-performance-function-references` — define functions outside render
- `list-performance-images` — optimise the images inside lists
- `list-performance-item-expensive` — move heavy work out of item rendering
- `list-performance-item-types` — declare item types for mixed-content lists

### 2. Animation (HIGH)

- `animation-gpu-properties` — animate transform and opacity only, so the GPU can carry it
- `animation-derived-value` — compute animated values with useDerivedValue
- `animation-gesture-detector-press` — prefer Gesture.Tap over Pressable for presses

### 3. Navigation (HIGH)

- `navigation-native-navigators` — choose native stack and native tabs over JavaScript navigators

### 4. Interface patterns (HIGH)

- `ui-expo-image` — render images through expo-image
- `ui-image-gallery` — use Galeria for image lightboxes
- `ui-pressable` — Pressable instead of TouchableOpacity
- `ui-safe-area-scroll` — respect safe areas inside ScrollViews
- `ui-scrollview-content-inset` — offset headers with contentInset
- `ui-menus` — use native context menus
- `ui-native-modals` — prefer native modals where they exist
- `ui-measure-views` — measure with onLayout, not measure()
- `ui-styling` — style with StyleSheet.create or Nativewind

### 5. State (MEDIUM)

- `react-state-minimize` — subscribe to as little state as possible
- `react-state-dispatcher` — pass callbacks through a dispatcher pattern
- `react-state-fallback` — show a fallback on the first render
- `react-compiler-destructure-functions` — destructure so the React Compiler can optimise
- `react-compiler-reanimated-shared-values` — handle shared values carefully under the compiler

### 6. Rendering (MEDIUM)

- `rendering-text-in-text-component` — every string lives inside a Text component
- `rendering-no-falsy-and` — do not gate rendering with a falsy &&

### 7. Monorepo (MEDIUM)

- `monorepo-native-deps-in-app` — native dependencies belong in the app package
- `monorepo-single-dependency-versions` — one version of each dependency across packages

### 8. Configuration (LOW)

- `fonts-config-plugin` — load custom fonts through config plugins
- `imports-design-system-folder` — organise design-system imports in their own folder
- `js-hoist-intl` — create Intl objects once, outside render

## Going deeper

Each rule has its own file with the reasoning and code:

```
rules/list-performance-virtualize.md
rules/animation-gpu-properties.md
```

Inside a rule file you will find why it matters, an incorrect example with its explanation, a correct example with its explanation, and further context or references.

For every rule expanded in one place, see `REFERENCE.md`.
