# Mobile UI — Swift + SwiftUI

Conventions for the mobile frontend built with **Swift + SwiftUI** (iOS native), organized as **one module per feature**. "Component" means a UI unit (a presentational SwiftUI `View`); "screen" means a routed, full-page `View`; "view model" means an `ObservableObject` that owns a screen's state and logic.

## Placeholders

Examples use **slots in angle brackets** that you replace with real names. The casing of the slot tells you the casing of the replacement.

| Slot | Replace with | Example |
| --- | --- | --- |
| `<feature>` | a feature folder | `Billing`, `Auth` |
| `<Screen>` | a routed screen | `CheckoutScreen` |
| `<Component>` | a presentational component | `PriceTag` |
| `<ViewModel>` / `<Screen>ViewModel` | a view model | `CheckoutViewModel` |
| `<name>` / `<NAME>` | a generic identifier (kebab / SCREAMING) | `billing-address` / `EMPTY_ADDRESS` |

Fixed names: SwiftUI primitives (`View`, `Text`, `Button`, `VStack`, `HStack`, `NavigationStack`), property wrappers (`@State`, `@StateObject`, `@ObservedObject`, `@Published`, `@Environment`), and Foundation/SwiftUI APIs.

## Document structure

Convention docs follow **`### Rule` → `### Why` → `### How to apply` → `### Exceptions`** per topic. Principle lists are exempt.

## Contents

- [design-principles.md](design-principles.md) — SOLID + architectural principles for component-based mobile UIs.
- [component-conventions.md](component-conventions.md) — Screens vs. components; one `body`, no hardcoded values, when to extract logic.
- [file-conventions.md](file-conventions.md) — One type per file, where each kind lives, and naming.
- [testing.md](testing.md) — minimal, critical-operations-only UI testing (one XCUITest per critical flow + a few unit tests).
