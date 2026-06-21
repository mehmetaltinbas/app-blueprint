# File & resource conventions

How Kotlin files and Android resources are split and named. Two zones: **Kotlin source** (`java/…`) and **resources** (`res/…`).

## One public class per Kotlin file

### Rule

Each `.kt` file holds **one public top-level declaration** — one class, interface, object, or a cohesive set of extension functions on one receiver — and the file is named after it. A `ViewModel`, a `Fragment`, a repository, a data class each get their own file.

### Why

- Kotlin allows multiple top-level declarations, but one-per-file keeps a symbol search landing on its owning file and keeps diffs small.
- Renaming or moving one class doesn't disturb unrelated neighbors.

### Exceptions

- Tightly-bound small types — a `sealed class`'s subclasses, a data class and its enum used only by it — may share the file. When in doubt, split.
- A file of related extension functions on one type (`StringExt.kt`) is fine; keep it focused.

## Avoid re-export/util dumping

### Rule

Don't accumulate a giant `Utils.kt`/`Extensions.kt` grab-bag. Group helpers by receiver/concern into focused files (`ViewExt.kt`, `DateFormat.kt`). This is the Kotlin counterpart of the "no barrels" rule.

## Resource naming

### Rule

Resources are global per module, so name them with a **type + feature prefix** in `snake_case`:

| Resource | Folder | Pattern |
| --- | --- | --- |
| Screen layout | `res/layout/` | `fragment_<feature>.xml` |
| List item layout | `res/layout/` | `item_<thing>.xml` |
| Reusable view layout | `res/layout/` | `view_<name>.xml` |
| Colors | `res/values/` | `colors.xml` (token names) |
| Dimensions | `res/values/` | `dimens.xml` |
| Strings | `res/values/` | `strings.xml` ([i18n.md](i18n.md)) |
| Themes/styles | `res/values/` | `themes.xml`, `styles.xml` |

Resource **ids** and **names** are `snake_case` (`tv_total`, `billing_submit`); generated binding/`R` references follow.

## Kotlin naming

- Classes/interfaces/objects: PascalCase; file matches (`<Feature>ViewModel.kt`).
- Functions/properties: camelCase. Constants: `SCREAMING_SNAKE_CASE` in a `companion object` or top-level `const val`.
- Screens end in `Fragment`/`Activity`; views end in `View`; ViewModels in `ViewModel`.

## Use ViewBinding, not `findViewById`

### Rule

Access views through the generated **ViewBinding** for the layout, never `findViewById`. One binding per layout file; it is a private implementation detail of the screen/view that owns it.
