# Mobile UI — TypeScript + React Native

Conventions for the mobile frontend built with **TypeScript + React Native** (Expo), organized as **one module per feature**. "Component" means a UI unit (a React Native view); "screen" means a routed, full-page component; "hook" means a reusable unit of stateful logic.

## Placeholders

Examples use **slots in angle brackets** that you replace with real names. The casing of the slot tells you the casing of the replacement.

| Slot | Replace with | Example |
| --- | --- | --- |
| `<feature>` | a feature folder | `billing`, `auth` |
| `<Screen>` | a routed screen | `CheckoutScreen` |
| `<Component>` | a presentational component | `PriceTag` |
| `<hook>` / `use<Name>` | a hook | `usePaymentMethod` |
| `<name>` / `<NAME>` | a generic identifier (kebab / SCREAMING) | `billing-address` / `EMPTY_ADDRESS` |

Fixed names: React Native primitives (`View`, `Text`, `Pressable`, `StyleSheet`, `useWindowDimensions`, `Platform`), framework hooks, and the navigation library.

## Document structure

Convention docs follow **`### Rule` → `### Why` → `### How to apply` → `### Exceptions`** per topic. Principle lists are exempt.

## Contents

- [design-principles.md](design-principles.md) — SOLID + architectural principles for component-based mobile UIs.
- [component-conventions.md](component-conventions.md) — Screens vs. components; one return statement, no hardcoded values, when to extract logic.
- [file-conventions.md](file-conventions.md) — One artifact per file, where each kind lives, and naming.
- [testing.md](testing.md) — minimal, critical-operations-only UI testing (one e2e per critical flow + a few unit tests).
