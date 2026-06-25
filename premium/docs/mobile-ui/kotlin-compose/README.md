# Mobile UI — Kotlin + Jetpack Compose

Conventions for the **mobile** frontend (`apps/mobile-ui`) built with **Kotlin + Jetpack Compose** — modern declarative Android UI (not the View/XML system), with **MVVM** (composables ↔ ViewModels ↔ repositories) and **unidirectional data flow**. Organized as **one module per feature**.

This is one mobile stack; for the chooser and the alternatives (Kotlin + XML for the View system, TypeScript + React Native), see the [mobile-ui index](../README.md). These mirror the [web UI docs](../../web-ui/README.md) — **same principles, mobile-native idioms.** Where the web uses the DOM, CSS, and Tailwind, this stack uses `@Composable` functions, a `MaterialTheme` design-token system, and `Modifier`-based layout.

For the (optional) cross-app contract and repository layout, see the [root README](../../../../README.md) and [shared/README.md](../../shared/README.md).

The docs are split into three buckets:

- **Architecture** — how the code is shaped: principles, feature-first packages, screen/component conventions, file conventions, shared building blocks, and copy.
- **Design system** — the single source for visual values: design tokens (`MaterialTheme`) and theming.
- **Patterns** — adaptive layout across screen sizes, orientations, densities, and configuration changes.

## Placeholders

Examples use **slots in angle brackets** that you replace with real names from your codebase. The casing of the slot tells you the casing of the replacement.

| Slot | Replace with | Example replacement |
| --- | --- | --- |
| `<feature>` | a feature package | `billing`, `auth` |
| `<Feature>` | the feature in class form | `Billing` |
| `<Screen>` | a routed screen composable | `CheckoutScreen` |
| `<Component>` | a reusable composable | `PriceTag` |
| `<model>` / `<Model>` | a data model/entity (val vs type) | `paymentMethod` / `PaymentMethod` |
| `<name>` / `<Name>` / `<NAME>` | a generic identifier (snake resource / Pascal / SCREAMING const) | `billing_address` / `BillingAddress` / `RETRY_LIMIT` |
| `<token>` | a design token | `colorScheme.surface` |

**Fixed, non-slot names** are only framework primitives you don't own — Compose/Android types (`@Composable`, `Modifier`, `MaterialTheme`, `Color`, `Dp`, `TextStyle`, `LaunchedEffect`, `remember`), state types (`StateFlow`, `androidx.lifecycle.ViewModel`), resource references (`stringResource`, `R.string.…`), the navigation library (Navigation-Compose), and your DI framework's annotations (e.g. Hilt `@HiltViewModel`, `@Inject`).

## Document structure

Convention docs follow a standard skeleton: a title + one-paragraph intro, then one `## <Topic>` section per rule, each with **`### Rule` → `### Why` → `### How to apply` → `### Exceptions`** (omit a part when it doesn't apply). Principle/overview docs are lists by nature and don't use this skeleton.

## Architecture

- [design-principles.md](architecture/design-principles.md) — SOLID and architectural principles for Compose MVVM with unidirectional data flow.
- [project-structure.md](architecture/project-structure.md) — Feature-first packages: one package per feature under `features/<feature>/` (UI composables, `<Feature>ViewModel`, data), a `navigation/` tree, and a single `shared/`.
- [component-conventions.md](architecture/component-conventions.md) — Screens vs. components; state hoisting; one composable renders one tree; side effects in the ViewModel / `LaunchedEffect`; no hardcoded values.
- [file-conventions.md](architecture/file-conventions.md) — One public composable/class per `.kt` file, where each kind lives, and naming (PascalCase composables, `snake_case` resources).
- [shared-module-usage.md](architecture/shared-module-usage.md) — Reuse shared composables/`Modifier` extensions/theme; revise the shared artifact when new behavior helps every consumer.
- [i18n.md](architecture/i18n.md) — All copy in `strings.xml` via `stringResource()`; `values-<lang>/` for translations; RTL via `start`/`end`.

## Design system

- [design-tokens.md](design-system/design-tokens.md) — Tokens as a `MaterialTheme` (color scheme, typography, shapes) plus a design-token object (`Color`, `Dp`, `TextStyle`); composables read `MaterialTheme.colorScheme`/tokens, never literals.
- [theming.md](design-system/theming.md) — A theme is a set of token values supplied by a `MaterialTheme`; one default theme with light/dark color schemes, system-aware via `isSystemInDarkTheme()`, extensible without touching composables.

## Patterns

- [responsiveness.md](patterns/responsiveness.md) — Adaptive layout with `BoxWithConstraints`/`WindowSizeClass`, density-independent `Dp`/`sp`, window insets / safe content, orientation, and configuration changes surviving in the ViewModel.

## Testing

- [testing.md](testing.md) — minimal, critical-operations-only UI testing (one Compose UI test per critical flow + a few ViewModel unit tests).
