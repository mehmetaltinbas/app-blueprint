# Mobile UI — Kotlin + XML

Conventions for the **mobile** frontend (`apps/mobile-ui`) built with **Kotlin + XML layouts** — the native Android **View** system (not Jetpack Compose), with **MVVM** (Fragments/Activities ↔ ViewModels ↔ repositories). Organized as **one module per feature**.

This is one mobile stack; for the chooser and the alternative (TypeScript + React Native), see the [mobile-ui index](../README.md). The *principles* match the other stacks; the *idioms* are native-Android: XML layouts, resource-based design tokens, ViewBinding, ConstraintLayout, and DayNight theming.

For the (optional) cross-app contract and repository layout, see the [root README](../../../../README.md) and [shared/README.md](../../shared/README.md).

The docs are split into three buckets:

- **Architecture** — how the code is shaped: principles, feature-first packages, screen/View conventions, file & resource conventions, shared building blocks, and copy.
- **Design system** — the single source for visual values: resource-based design tokens and theming.
- **Patterns** — adaptive layout across screen sizes, orientations, densities, and configuration changes.

## Placeholders

Examples use **slots in angle brackets** that you replace with real names. The casing of the slot tells you the casing of the replacement.

| Slot | Replace with | Example replacement |
| --- | --- | --- |
| `<feature>` | a feature package | `billing`, `auth` |
| `<Feature>` | the feature in class form | `Billing` |
| `<Screen>` | a routed screen (Fragment/Activity) | `CheckoutFragment` |
| `<View>` | a custom view | `PriceTagView` |
| `<model>` / `<Model>` | a data model/entity (val vs class) | `paymentMethod` / `PaymentMethod` |
| `<name>` / `<NAME>` | a generic identifier (snake resource / SCREAMING const) | `retry_limit` / `RETRY_LIMIT` |

**Fixed, non-slot names** are only framework primitives you don't own — Android/Kotlin types (`Fragment`, `ViewModel`, `View`, `ConstraintLayout`), resource references (`@color/…`, `@dimen/…`, `@string/…`, `?attr/…`), and your DI framework's annotations (e.g. Hilt `@Inject`, `@Module`).

## Document structure

Convention docs follow a standard skeleton: a title + one-paragraph intro, then one `## <Topic>` section per rule, each with **`### Rule` → `### Why` → `### How to apply` → `### Exceptions`** (omit a part when it doesn't apply). Principle/overview docs are lists by nature and don't use this skeleton.

## Architecture

- [design-principles.md](architecture/design-principles.md) — SOLID and architectural principles for Kotlin/Android MVVM.
- [project-structure.md](architecture/project-structure.md) — Feature-first packages (or feature modules), `res/` resource layout, and a single `shared/`.
- [component-conventions.md](architecture/component-conventions.md) — Screens (Fragments) vs. views; logic in ViewModels; ViewBinding; no logic in the View layer.
- [file-conventions.md](architecture/file-conventions.md) — One public class per `.kt` file; resource file naming (`fragment_…`, `item_…`, `colors.xml`, `dimens.xml`).
- [shared-module-usage.md](architecture/shared-module-usage.md) — Reuse shared views/base classes/styles; revise the shared artifact when new behavior helps every consumer.
- [i18n.md](architecture/i18n.md) — All copy in `strings.xml`; `values-<lang>/` for translations; RTL via `start`/`end`.

## Design system

- [design-tokens.md](design-system/design-tokens.md) — Tokens as Android resources (`colors.xml`, `dimens.xml`) and theme attributes (`?attr/…`); referenced, never inlined; plus the elevation and text-appearance scales.
- [theming.md](design-system/theming.md) — A theme is a set of resource values in `themes.xml`; one default theme with a `values-night/` variant, system-aware via DayNight.

## Patterns

- [responsiveness.md](patterns/responsiveness.md) — ConstraintLayout, resource qualifiers (`sw600dp`, `-land`), density buckets, `dp`/`sp`, window insets, and configuration changes.

## Testing

- [testing.md](testing.md) — minimal, critical-operations-only UI testing (one e2e per critical flow + a few unit tests).
