# Mobile UI — Swift + SwiftUI

Conventions for the **mobile** frontend (`apps/mobile-ui`) built with **Swift + SwiftUI** (iOS native), organized as **one module per feature**. "Component" means a UI unit (a presentational SwiftUI `View`); "screen" means a routed, full-page `View`; "view model" means an `ObservableObject` that owns a screen's state and logic.

This is one mobile stack; for the chooser and the alternatives, see the [mobile-ui index](../README.md). These mirror the [web UI docs](../../web-ui/README.md) — **same principles, mobile-native idioms.** Where the web uses the DOM, CSS, and Tailwind, this stack uses SwiftUI `View` structs, a Swift token layer (enums/structs of constants + an Asset Catalog), and stack-based layout.

For the (optional) cross-app contract and repository layout, see the [root README](../../../../README.md) and [shared/README.md](../../shared/README.md).

The docs are split into three buckets:

- **Architecture** — how the mobile code is shaped: principles and conventions for screens, components, files, shared building blocks, and copy.
- **Design system** — the single source for visual values: design tokens and theming.
- **Patterns** — adaptive layout across screen sizes, orientations, and devices.

## Placeholders

Examples use **slots in angle brackets** that you replace with real names from your codebase. The casing of the slot tells you the casing of the replacement.

| Slot | Replace with | Example replacement |
| --- | --- | --- |
| `<feature>` | a feature folder | `Billing`, `Auth` |
| `<Screen>` | a routed screen | `CheckoutScreen` |
| `<Component>` | a presentational component | `PriceTag` |
| `<ViewModel>` / `<Screen>ViewModel` | a view model | `CheckoutViewModel` |
| `<model>` / `<Model>` | a data model/entity (field vs type) | `paymentMethod` / `PaymentMethod` |
| `<name>` / `<Name>` / `<NAME>` | a generic identifier (kebab / Pascal / SCREAMING) | `billing-address` / `BillingAddress` / `EMPTY_ADDRESS` |
| `<token>` | a design token | `Theme.color.surface` |

**Fixed, non-slot names** are only framework primitives you don't own — SwiftUI primitives (`View`, `Text`, `Button`, `VStack`, `HStack`, `ZStack`, `NavigationStack`, `GeometryReader`), property wrappers (`@State`, `@StateObject`, `@ObservedObject`, `@Published`, `@Environment`, `@EnvironmentObject`), and Foundation/SwiftUI APIs (`String(localized:)`, `LocalizedStringKey`).

## Document structure

Convention docs follow a standard skeleton: a title + one-paragraph intro, then one `## <Topic>` section per rule, each with **`### Rule` → `### Why` → `### How to apply` → `### Exceptions`** (omit a part when it doesn't apply). Principle/overview docs are lists by nature and don't use this skeleton.

## Architecture

- [design-principles.md](architecture/design-principles.md) — SOLID and architectural principles for component-based mobile UIs.
- [project-structure.md](architecture/project-structure.md) — Feature-first source tree: one folder per feature under `Features/` (`Views/` + `ViewModels/`), and a single `Shared/`.
- [component-conventions.md](architecture/component-conventions.md) — Screens vs. components; one `body`, no hardcoded values, when to extract logic into a view model.
- [file-conventions.md](architecture/file-conventions.md) — One type per `.swift` file, where each kind lives, and naming.
- [shared-module-usage.md](architecture/shared-module-usage.md) — Reuse the shared views and view modifiers instead of hand-rolling; revise the shared artifact when new behavior helps every consumer.
- [i18n.md](architecture/i18n.md) — User-facing copy comes from localization keys; English base, device-locale aware, RTL-ready.

## Design system

- [design-tokens.md](design-system/design-tokens.md) — Tokens as a Swift token layer: colors (Asset Catalog + a `Theme`), spacing, type, radii, shadow/elevation, the stacking scale, and size classes (the one source for phone/tablet thresholds).
- [theming.md](design-system/theming.md) — A theme is a set of token values supplied through `@Environment`; one default theme, system-color-scheme aware, extensible without touching components.

## Patterns

- [responsiveness.md](patterns/responsiveness.md) — Stack-first adaptive layout, `GeometryReader`/size classes, safe areas, orientation, Dynamic Type, and device differences.

## Testing

- [testing.md](testing.md) — minimal, critical-operations-only UI testing (one XCUITest per critical flow + a few XCTest unit tests).
