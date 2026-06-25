# Mobile UI — Dart + Flutter

Conventions for the mobile frontend built with **Dart + Flutter**, organized as **one module per feature**. "Component" means a reusable widget; "screen" means a routed, full-page widget; "notifier"/"view-model" means a unit of stateful logic that widgets watch.

## Placeholders

Examples use **slots in angle brackets** that you replace with real names. The casing of the slot tells you the casing of the replacement.

| Slot | Replace with | Example |
| --- | --- | --- |
| `<feature>` | a feature folder | `billing`, `auth` |
| `<Screen>` | a routed screen widget | `CheckoutScreen` |
| `<Component>` | a presentational widget | `PriceTag` |
| `<notifier>` / `<Notifier>` | a view-model/notifier | `paymentMethodNotifier` |
| `<name>` / `<Name>` | a generic identifier (snake / Pascal) | `billing_address` / `BillingAddress` |

Fixed names: Flutter widgets (`StatelessWidget`, `StatefulWidget`, `Container`, `Text`, `Row`, `Column`, `MediaQuery`, `Theme`, `SafeArea`), the state-management library, and the navigation library.

## Document structure

Convention docs follow **`### Rule` → `### Why` → `### How to apply` → `### Exceptions`** per topic. Principle lists are exempt.

## Contents

- [design-principles.md](design-principles.md) — SOLID + architectural principles for widget-based mobile UIs.
- [component-conventions.md](component-conventions.md) — Screens vs. widgets; one build method, no hardcoded values, when to extract logic.
- [file-conventions.md](file-conventions.md) — One public widget/class per file, where each kind lives, and naming.
- [testing.md](testing.md) — minimal, critical-operations-only UI testing (one integration test per critical flow + a few widget/unit tests).
