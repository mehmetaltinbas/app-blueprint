# File conventions

How small, reusable artifacts — screens, widgets, notifiers, constants, utilities, models, enums — are split into files and where they live in the mobile source tree.

> "Notifier" means a unit of stateful logic that widgets watch. Filenames are `snake_case` with an optional `_<kind>` suffix plus the `.dart` extension.

## Granularity

### Rule

**One public widget/class per file — and nothing else public in the file.** Each file holds exactly one of: one screen, one widget, one notifier, one constant group, one utility, one model/class, one enum.

- screen file — one screen (`<name>_screen.dart`, class `PascalCaseScreen`)
- widget file — one widget (`<name>.dart`, class `PascalCase`)
- `<name>_notifier.dart` — one notifier / view-model
- `<name>_constant.dart` — one constant (group)
- `<name>_util.dart` — one utility function
- `<name>_model.dart` — one model / entity class
- `<name>_enum.dart` — one enum

Related artifacts of one kind may be grouped under a sub-folder, each in its own file. **No barrel/`index` re-export file.**

### Why

- A search for the symbol lands on the file that owns it, not a 200-line aggregate.
- Renaming or moving one artifact doesn't disturb unrelated neighbors.
- No barrels keeps import paths explicit and avoids "import everything" churn.

## Style placement

### Rule

A widget's styling lives in the **same file**, built from [design tokens](../design-system/design-tokens.md) (`Theme.of(context)` and the tokens classes) — not as inline magic numbers, and not in a separate stylesheet module. The widget file still has exactly one *public* artifact (the widget); any private style helpers are non-exported details.

### Why

- Colocated styling keeps the look next to the markup it describes.
- Referencing tokens (not raw values) keeps the widget themeable.

## Placement

### Rule

Each kind of artifact lives in its own directory inside the feature that owns it; cross-feature artifacts live under `lib/shared/` mirroring the same layout.

| Kind | Directory | Filename pattern |
| --- | --- | --- |
| Screen | `presentation/screens/` | `<name>_screen.dart` |
| Widget | `presentation/widgets/` | `<name>.dart` |
| Notifier | `application/` | `<name>_notifier.dart` |
| Constant | `constants/` | `<name>_constant.dart` |
| Utility | `utils/` | `<name>_util.dart` |
| Model / entity | `domain/` | `<name>_model.dart` |
| Enum | `enums/` | `<name>_enum.dart` |

## Naming

- **Files**: always `snake_case` (Dart convention), e.g. `payment_method_notifier.dart`.
- **Screens/widgets**: file `snake_case`, class PascalCase matching the screen/widget; screens end in `Screen`.
- **Classes/enums/models**: PascalCase. **Constants**: `lowerCamelCase` (Dart `const`/`static const`); a SCREAMING_SNAKE name is not the Dart convention.

## Exceptions

- Localization/translation data (`.arb` files and generated `AppLocalizations`) are exempt — they are data tables / generated code, not modules (see [i18n.md](i18n.md)).
- A type meaningless without its sibling (a small value object used by exactly one class) may share its file. When in doubt, split.
