# Mobile UI — TypeScript + React Native

Conventions for the **mobile** frontend (`apps/mobile-ui`) built with **TypeScript + React Native** (Expo), organized as **one module per feature**. "Component" means a UI unit (a React Native view); "screen" means a routed, full-page component; "hook" means a reusable unit of stateful logic.

This is one mobile stack; for the chooser and the alternative (Kotlin + XML), see the [mobile-ui index](../README.md). These mirror the [web UI docs](../../web-ui/README.md) — **same principles, mobile-native idioms.** Where the web uses the DOM, CSS, and Tailwind, this stack uses React Native primitives, a TypeScript theme object, and flex layout.

For the (optional) cross-app contract and repository layout, see the [root README](../../../../README.md) and [shared/README.md](../../shared/README.md).

The docs are split into three buckets:

- **Architecture** — how the mobile code is shaped: principles and conventions for screens, components, files, shared building blocks, and copy.
- **Design system** — the single source for visual values: design tokens and theming.
- **Patterns** — adaptive layout across screen sizes, orientations, and platforms.

## Placeholders

Examples use **slots in angle brackets** that you replace with real names from your codebase. The casing of the slot tells you the casing of the replacement.

| Slot | Replace with | Example replacement |
| --- | --- | --- |
| `<feature>` | a feature folder | `billing`, `auth` |
| `<Screen>` | a routed screen | `CheckoutScreen` |
| `<Component>` | a presentational component | `PriceTag` |
| `<hook>` / `use<Name>` | a hook | `usePaymentMethod` |
| `<model>` / `<Model>` | a data model/entity (field vs type) | `paymentMethod` / `PaymentMethod` |
| `<name>` / `<Name>` / `<NAME>` | a generic identifier (kebab / Pascal / SCREAMING) | `billing-address` / `BillingAddress` / `EMPTY_ADDRESS` |
| `<token>` | a design token | `colors.surface` |

**Fixed, non-slot names** are only framework primitives you don't own — React Native primitives (`View`, `Text`, `Pressable`, `StyleSheet`, `useWindowDimensions`, `useColorScheme`, `Platform`, `SafeAreaView`), framework hooks, and the navigation library (e.g. React Navigation).

## Document structure

Convention docs follow a standard skeleton: a title + one-paragraph intro, then one `## <Topic>` section per rule, each with **`### Rule` → `### Why` → `### How to apply` → `### Exceptions`** (omit a part when it doesn't apply). Principle/overview docs are lists by nature and don't use this skeleton.

## Architecture

- [design-principles.md](architecture/design-principles.md) — SOLID and architectural principles for component-based mobile UIs.
- [project-structure.md](architecture/project-structure.md) — Feature-first source tree: one folder per feature under `src/features/` (screens + components), a `src/navigation/` tree, and a single `src/shared/`.
- [component-conventions.md](architecture/component-conventions.md) — Screens vs. components; one return statement, no hardcoded values, when to extract logic.
- [file-conventions.md](architecture/file-conventions.md) — One artifact per file, where each kind lives, and naming.
- [shared-module-usage.md](architecture/shared-module-usage.md) — Reuse the shared primitives instead of hand-rolling; revise the shared artifact when new behavior helps every consumer.
- [i18n.md](architecture/i18n.md) — User-facing copy comes from i18n keys; English default, device-locale aware, RTL-ready.

## Design system

- [design-tokens.md](design-system/design-tokens.md) — Tokens as a single TypeScript theme object: colors, spacing, type, radii, shadow/elevation, the z-index/elevation scale, and size classes (the one source for phone/tablet thresholds).
- [theming.md](design-system/theming.md) — A theme is a set of token values supplied through a theme provider; one default theme, system-color-scheme aware, extensible without touching components.

## Patterns

- [responsiveness.md](patterns/responsiveness.md) — Flex-first adaptive layout, `useWindowDimensions`, safe areas, orientation, density, platform differences, and font scaling.

## Testing

- [testing.md](testing.md) — minimal, critical-operations-only UI testing (one e2e per critical flow + a few unit tests).
