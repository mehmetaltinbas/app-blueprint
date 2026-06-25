# File conventions

How small, reusable artifacts — screen composables, reusable components, ViewModels, constants, utilities, types, enums — are split into files and where they live in the mobile source tree.

> "Component" means a reusable composable; "screen" means a routed composable. Source files are Kotlin `.kt`; resources are XML in `res/`.

## Granularity

### Rule

**One public artifact per file — and nothing else public in the file.** Each file holds exactly one of: one screen composable, one reusable component composable, one ViewModel, one constant, one utility/extension function, one data type, one enum/sealed type.

- screen file — one routed composable (`PascalCase.kt`, e.g. `CheckoutScreen.kt`)
- component file — one reusable composable (`PascalCase.kt`, e.g. `PriceTag.kt`)
- ViewModel file — one ViewModel (`<Feature>ViewModel.kt`)
- constant file — one constant object (`<Name>.kt`)
- utility/extension file — one function or one cohesive `Modifier` extension (`<Name>Ext.kt`)
- type file — one `data class` / `interface` (`<Name>.kt`)
- enum/sealed file — one `enum class` / `sealed interface` (`<Name>.kt`)

A small `private` helper or `@Preview` used only by the file's public artifact may share the file. No barrel/re-export file.

### Why

- A search for the symbol lands on the file that owns it, not a 200-line aggregate.
- Renaming or moving one artifact doesn't disturb unrelated neighbors.
- Keeping helpers `private` to their one consumer keeps import paths explicit.

## Styles live with the composable, read from the theme

### Rule

A composable's styling is expressed **inline on `Modifier`s and Material parameters in the same composable**, reading values from `MaterialTheme.colorScheme`/`MaterialTheme.typography`/the [design tokens](../design-system/design-tokens.md) — not from raw literals and not from a separate stylesheet module (there is none in Compose). Recurring style is captured as a `Modifier` extension or a shared composable, not copy-pasted.

### Why

- Compose has no stylesheet layer; styling is the `Modifier` chain. Reading tokens (not raw values) keeps the composable themeable; extracting a recurring chain into a `Modifier` extension keeps it DRY.

## Placement

### Rule

Each kind of artifact lives in its package inside the feature that owns it; cross-feature artifacts live under `shared/` mirroring the same layout.

| Kind | Package | Filename pattern |
| --- | --- | --- |
| Screen composable | `ui/` | `PascalCaseScreen.kt` |
| Component composable | `ui/` | `PascalCase.kt` |
| ViewModel | `features/<feature>/` | `<Feature>ViewModel.kt` |
| Constant | `constants/` | `<Name>.kt` |
| Utility / extension | `util/` | `<Name>Ext.kt` |
| Data type | `model/` | `<Name>.kt` |
| Enum / sealed type | `model/` | `<Name>.kt` |
| String resource | `res/values/` | `strings.xml` (see [i18n.md](i18n.md)) |

## Naming

- **Composables**: **PascalCase** matching the function name; screens end in `Screen`; reusable components are named for what they render (a noun: `PriceTag`, `AvatarRow`).
- **ViewModels**: `<Feature>ViewModel`.
- **Classes/types/enums**: PascalCase. **Constants**: SCREAMING_SNAKE_CASE. **Functions/properties**: camelCase.
- **Resources** (strings, drawables, fonts): `snake_case` (`billing_title`, `ic_chevron_right`).

## Exceptions

- Localization/translation resources are exempt from the one-artifact-per-file rule — `strings.xml` is a resource table, not a module (see [i18n.md](i18n.md)).
- A type meaningless without its sibling (a discriminator used by exactly one `sealed interface`, or a small UI-state class used by one ViewModel) may share its file. When in doubt, split.
