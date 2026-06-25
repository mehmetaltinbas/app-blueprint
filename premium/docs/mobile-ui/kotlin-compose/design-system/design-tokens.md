# Design tokens

Design tokens are the **single source of truth for every visual value** in the app — color, spacing, radius, typography, shape, elevation. In Compose they are a **`MaterialTheme`** (color scheme, typography, shapes) plus a small **design-token object** for values Material doesn't cover (a spacing scale, custom radii, size-class thresholds). Composables read tokens, never raw literals. This is what lets the whole app restyle (or [re-theme](theming.md)) from one place.

There is no CSS or `dimens.xml` indirection here: tokens are typed Kotlin (`Color`, `Dp`, `TextStyle`) surfaced through `MaterialTheme` and a `CompositionLocal`, consumed via `MaterialTheme.colorScheme` / `MaterialTheme.typography` / the token object.

## Core rule

### Rule

Never write a raw visual value in a composable (`Color(0xFF9B1B30)`, `13.dp`, `17.sp`). Use the token that names it, read from the theme. If a value you need has no token, add one — don't inline the literal.

```kotlin
// theme/Tokens.kt — values Material's scheme doesn't cover
data class Spacing(val xs: Dp = 4.dp, val sm: Dp = 8.dp, val md: Dp = 16.dp, val lg: Dp = 24.dp, val xl: Dp = 32.dp)
val LocalSpacing = staticCompositionLocalOf { Spacing() }

// theme/Color.kt — the color scheme (semantic, fed into MaterialTheme)
val LightColors = lightColorScheme(surface = Color(0xFFFFFFFF), onSurface = Color(0xFF111111), primary = Color(0xFF9B1B30) /* … */)

// in a composable — read tokens, never raw values
@Composable
fun PriceTag() {
    Surface(
        color = MaterialTheme.colorScheme.surface,
        shape = MaterialTheme.shapes.medium,
    ) {
        Text(
            text = "…",
            style = MaterialTheme.typography.bodyLarge,
            modifier = Modifier.padding(LocalSpacing.current.md),
        )
    }
}
```

### Why

- **One change updates everywhere.** Adjusting `spacing.md` (or a scheme color) reflows/recolors the app; a hardcoded `16.dp` doesn't.
- **Consistency for free** — a fixed scale prevents fifteen almost-identical greys or six almost-equal paddings.
- **Theming becomes possible** — because composables reference tokens, swapping the color scheme swaps the look without touching composables (see [theming.md](theming.md)).

## Token categories

| Category | Where | Read via |
| --- | --- | --- |
| Color | `ColorScheme` (semantic: `surface`, `onSurface`, `primary`) | `MaterialTheme.colorScheme.*` |
| Typography | `Typography` (`TextStyle` per role) | `MaterialTheme.typography.*` |
| Shape / radius | `Shapes` | `MaterialTheme.shapes.*` |
| Spacing | a `Spacing` token object via `CompositionLocal` | `LocalSpacing.current.*` |
| Elevation | `Dp` tokens (Material elevation params) | the token object / Material defaults |
| Size classes | thresholds in the token layer | see [Size classes](#size-classes-one-source) |

## Typography respects accessibility scaling

### Rule

Type tokens are `TextStyle`s sized in **`sp`** (scale-independent pixels), so text honors the user's font-size setting. Non-text dimensions use **`Dp`**. Never size text in `dp`; let it scale unless a hard constraint requires otherwise.

### Why

- `sp` respects accessibility font scaling; `dp` would lock text size and break it.

## Elevation and stacking

### Rule

Depth comes from named **elevation** `Dp` tokens applied via Material elevation parameters (`Surface(tonalElevation = …)`, `Card`'s elevation) — not arbitrary per-composable numbers. Compose draws in declaration order within a parent; reserve `Modifier.zIndex(…)` for the rare overlap case and source it from an ordered token, never a raw number.

## Size classes (one source)

### Rule

Mobile doesn't use CSS breakpoints. Define the **phone/tablet (and orientation) thresholds once** in the token layer, and derive every size-reactive decision from that single definition — via `WindowSizeClass` or a `BoxWithConstraints` compared against the shared threshold — never a re-hardcoded width number in a composable. See [../patterns/responsiveness.md](../patterns/responsiveness.md).

```kotlin
object SizeClass { val tabletMinWidth: Dp = 600.dp }  // one source; responsiveness reads this
```

### Why

- If layout and logic each keep their own width numbers, they drift. One source keeps them in agreement.

## How to add a token

1. Add the value to the relevant token set in `theme/` (`ColorScheme`, `Typography`, `Shapes`, or the `Spacing`/token object).
2. If it's themeable, give it a value in each [theme](theming.md) variant (light and dark color scheme).
3. Read it via `MaterialTheme.*` / `LocalSpacing.current` in composables — never the raw value.
