# Mobile UI — Kotlin + XML

Conventions for the mobile frontend built with **Kotlin + XML layouts** — the native Android **View** system (not Jetpack Compose), with **MVVM** (Fragments/Activities ↔ ViewModels ↔ repositories). Organized as **one module per feature**.

## Placeholders

Examples use **slots in angle brackets** that you replace with real names. The casing of the slot tells you the casing of the replacement.

| Slot | Replace with | Example |
| --- | --- | --- |
| `<feature>` | a feature package | `billing`, `auth` |
| `<Feature>` | the feature in class form | `Billing` |
| `<Screen>` | a routed screen (Fragment/Activity) | `CheckoutFragment` |
| `<View>` | a custom view | `PriceTagView` |
| `<name>` / `<NAME>` | a generic identifier (snake resource / SCREAMING const) | `retry_limit` / `RETRY_LIMIT` |

Fixed names: Android/Kotlin types (`Fragment`, `ViewModel`, `View`, `ConstraintLayout`) and resource references (`@string/…`, `@color/…`, `@dimen/…`, `?attr/…`).

## Document structure

Convention docs follow **`### Rule` → `### Why` → `### How to apply` → `### Exceptions`** per topic. Principle lists are exempt.

## Contents

- [design-principles.md](design-principles.md) — SOLID + architectural principles for Kotlin/Android MVVM.
- [component-conventions.md](component-conventions.md) — Screens (Fragments) vs. views; logic in ViewModels; ViewBinding.
- [file-conventions.md](file-conventions.md) — One public class per `.kt` file; resource naming.
- [testing.md](testing.md) — minimal, critical-operations-only UI testing (one e2e per critical flow + a few unit tests).
