# Mobile UI — Dart + Flutter

Conventions for the **mobile** frontend (`apps/mobile-ui`) built with **Dart + Flutter**, organized as **one module per feature**. "Component" means a reusable widget; "screen" means a routed, full-page widget; "view-model"/"notifier" means a unit of stateful logic that widgets watch.

This is one mobile stack; for the chooser and the alternatives, see the [mobile-ui index](../README.md). These mirror the [web UI docs](../../web-ui/README.md) — **same principles, mobile-native idioms.** Where the web uses the DOM, CSS, and Tailwind, this stack uses Flutter widgets, a Dart `ThemeData` + tokens classes, and flex layout.

For the (optional) cross-app contract and repository layout, see the [root README](../../../../README.md) and [shared/README.md](../../shared/README.md).

The docs are split into three buckets:

- **Architecture** — how the mobile code is shaped: principles and conventions for screens, widgets, files, shared building blocks, and copy.
- **Design system** — the single source for visual values: design tokens and theming.
- **Patterns** — adaptive layout across screen sizes, orientations, and platforms.

## Placeholders

Examples use **slots in angle brackets** that you replace with real names from your codebase. The casing of the slot tells you the casing of the replacement.

| Slot | Replace with | Example replacement |
| --- | --- | --- |
| `<feature>` | a feature folder | `billing`, `auth` |
| `<Screen>` | a routed screen widget | `CheckoutScreen` |
| `<Component>` | a presentational widget | `PriceTag` |
| `<notifier>` / `<Notifier>` | a view-model/notifier | `paymentMethodNotifier` / `PaymentMethodNotifier` |
| `<model>` / `<Model>` | a data model/entity (field vs type) | `paymentMethod` / `PaymentMethod` |
| `<name>` / `<Name>` / `<NAME>` | a generic identifier (snake / Pascal / SCREAMING) | `billing_address` / `BillingAddress` / `emptyAddress` |
| `<token>` | a design token | `AppColors.surface` |

**Fixed, non-slot names** are only framework primitives you don't own — Flutter widgets (`StatelessWidget`, `StatefulWidget`, `Container`, `Text`, `Row`, `Column`, `Expanded`, `MediaQuery`, `Theme`, `SafeArea`, `LayoutBuilder`), the state-management library (e.g. Riverpod), and the navigation library (e.g. `Navigator`/`go_router`).

## Document structure

Convention docs follow a standard skeleton: a title + one-paragraph intro, then one `## <Topic>` section per rule, each with **`### Rule` → `### Why` → `### How to apply` → `### Exceptions`** (omit a part when it doesn't apply). Principle/overview docs are lists by nature and don't use this skeleton.

## Architecture

- [design-principles.md](architecture/design-principles.md) — SOLID and architectural principles for widget-based mobile UIs.
- [project-structure.md](architecture/project-structure.md) — Feature-first source tree: one folder per feature under `lib/features/` (presentation + state + domain + data), and a single `lib/shared/`.
- [component-conventions.md](architecture/component-conventions.md) — Screens vs. widgets; one build method, no hardcoded values, when to extract logic.
- [file-conventions.md](architecture/file-conventions.md) — One public widget/class per file, where each kind lives, and naming.
- [shared-module-usage.md](architecture/shared-module-usage.md) — Reuse the shared widgets/theme extensions instead of hand-rolling; revise the shared artifact when new behavior helps every consumer.
- [i18n.md](architecture/i18n.md) — User-facing copy comes from i18n keys; English default, device-locale aware, RTL-ready.

## Design system

- [design-tokens.md](design-system/design-tokens.md) — Tokens as a Dart `ThemeData` plus tokens classes (`AppColors`, `AppSpacing`, `AppRadii`, `AppTextStyles`): colors, spacing, type, radii, elevation, the z-order scale, and size classes (the one source for phone/tablet thresholds).
- [theming.md](design-system/theming.md) — A theme is a `ThemeData` value supplied at the app root; one default theme, `ThemeMode`/platform-brightness aware, extensible without touching widgets.

## Patterns

- [responsiveness.md](patterns/responsiveness.md) — Flex-first adaptive layout, `MediaQuery`/`LayoutBuilder`, safe areas, orientation, density, platform differences, and text scaling.

## Testing

- [testing.md](testing.md) — minimal, critical-operations-only UI testing (one integration test per critical flow + a few widget/unit tests).
