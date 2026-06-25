# Mobile UI — Kotlin + Jetpack Compose

Conventions for the mobile frontend built with **Kotlin + Jetpack Compose** — modern declarative Android UI, with **MVVM** (composables ↔ ViewModels ↔ repositories) and **unidirectional data flow**. Organized as **one module per feature**. "Component" means a reusable composable; "screen" means a routed composable; "ViewModel" holds a screen's state and logic.

## Placeholders

Examples use **slots in angle brackets** that you replace with real names. The casing of the slot tells you the casing of the replacement.

| Slot | Replace with | Example |
| --- | --- | --- |
| `<feature>` | a feature package | `billing`, `auth` |
| `<Feature>` | the feature in class form | `Billing` |
| `<Screen>` | a routed screen composable | `CheckoutScreen` |
| `<Component>` | a reusable composable | `PriceTag` |
| `<name>` / `<NAME>` | a generic identifier (snake resource / SCREAMING const) | `billing_address` / `RETRY_LIMIT` |

Fixed names: Compose/Android primitives (`@Composable`, `Modifier`, `MaterialTheme`, `LaunchedEffect`, `remember`), state types (`StateFlow`, `androidx.lifecycle.ViewModel`), `stringResource`, and the navigation library (Navigation-Compose).

## Document structure

Convention docs follow **`### Rule` → `### Why` → `### How to apply` → `### Exceptions`** per topic. Principle lists are exempt.

## Contents

- [design-principles.md](design-principles.md) — SOLID + architectural principles for Compose MVVM with unidirectional data flow.
- [component-conventions.md](component-conventions.md) — Screens vs. components; state hoisting; one composable renders one tree; no hardcoded values, when to extract logic.
- [file-conventions.md](file-conventions.md) — One public composable/class per file, where each kind lives, and naming.
- [testing.md](testing.md) — minimal, critical-operations-only UI testing (one Compose UI test per critical flow + a few ViewModel unit tests).
