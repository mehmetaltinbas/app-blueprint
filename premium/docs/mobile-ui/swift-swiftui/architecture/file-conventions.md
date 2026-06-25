# File conventions

How small, reusable artifacts — screens, components, view models, constants, utilities, types, enums — are split into files and where they live in the mobile source tree.

> "View model" means an `ObservableObject` that owns a screen's state and logic. Swift's convention is **one primary type per `.swift` file**, with the filename matching the type.

## Granularity

### Rule

**One type per file — and nothing else in the file.** Each file holds exactly one of: one screen, one component, one view model, one constant container, one utility type, one struct/type, one protocol, one enum.

- screen file — one screen (`PascalCaseScreen.swift`)
- component file — one component (`PascalCase.swift`)
- view-model file — one view model (`PascalCaseViewModel.swift`)
- constant file — one constant container (`PascalCase.swift`)
- utility file — one utility type (`PascalCase.swift`)
- model/type file — one struct/type (`PascalCase.swift`)
- protocol file — one protocol (`PascalCase.swift`)
- enum file — one enum (`PascalCase.swift`)

Related types of one kind may be grouped under a sub-folder, each in its own file. No catch-all aggregate file.

### Why

- A search for the symbol lands on the file that owns it, not a 200-line aggregate.
- Renaming or moving one type doesn't disturb unrelated neighbors.
- One type per file keeps imports implicit (Swift module-wide) while keeping each file's purpose obvious.

### Exceptions

- A small private nested type meaningful only inside its owner (a discriminator enum used by exactly one view model) may share the file. When in doubt, split.

## Style placement

### Rule

A component's styling lives in the **same file**, applied through view modifiers that read [design tokens](../design-system/design-tokens.md) — not as inline magic numbers, and not in a separate styling file. The file still has exactly one public type (the view); any private styling helper (a small `ViewModifier`, a private computed style) is a non-exported detail.

### Why

- Colocated, token-reading modifiers keep styling next to the markup it describes.
- Reading tokens (not raw values) keeps the component themeable.

## Placement

### Rule

Each kind of artifact lives in its own directory inside the feature that owns it; cross-feature artifacts live under `Shared/` mirroring the same layout.

| Kind | Directory | Filename pattern |
| --- | --- | --- |
| Screen | `Views/` | `PascalCaseScreen.swift` |
| Component | `Views/` | `PascalCase.swift` |
| View model | `ViewModels/` | `PascalCaseViewModel.swift` |
| Model / type | `Models/` | `PascalCase.swift` |
| Utility | `Utils/` | `PascalCase.swift` |
| Enum | `Enums/` | `PascalCase.swift` |
| View modifier | `Modifiers/` | `PascalCase.swift` |

## Naming

- **Screens/components/view models**: PascalCase filename matching the type; screens end in `Screen` (or `View`); view models end in `ViewModel`.
- **Everything else**: PascalCase matching the contained type (Swift convention — the file is named for the type).
- Constants in `static let` containers use lowerCamelCase members; types/protocols/enums/views PascalCase; methods/properties lowerCamelCase.

## Exceptions

- Localization/string-catalog data tables are exempt — they are data tables, not types (see [i18n.md](i18n.md)).
- A type meaningless without its sibling (a discriminator enum used by exactly one struct) may share its file. When in doubt, split.
