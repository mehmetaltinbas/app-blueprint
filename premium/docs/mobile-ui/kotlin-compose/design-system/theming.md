# Theming

A **theme** is a complete set of values for the [design tokens](design-tokens.md), supplied by a `MaterialTheme` at the root of the composition. Because composables read tokens (`MaterialTheme.colorScheme`, `MaterialTheme.typography`, `LocalSpacing.current`) and never raw values, the entire look is swappable by changing which token-value set the theme supplies — without touching a single composable.

> The app ships with **one default theme** initially, with **light and dark color schemes**. Additional themes (high-contrast, per-brand) are added **on the developer's request**. Nothing below assumes more than the default theme exists.

## Tokens are read from `MaterialTheme`

### Rule

Token values are supplied by an app `MaterialTheme` (a wrapper that passes a `colorScheme`, `typography`, `shapes`, and any custom token `CompositionLocal`s) at the root, and read in composables via `MaterialTheme.*` / `LocalSpacing.current`. There is no global `.dark` class (that's a web mechanism); on Compose the active theme is the value the root provides.

```kotlin
// App.kt
AppTheme {              // wraps MaterialTheme + LocalSpacing provider
    AppNavHost()
}

// any composable
val colors = MaterialTheme.colorScheme
// styling references colors.*, MaterialTheme.typography.*, LocalSpacing.current.*
```

### Why

- One root `MaterialTheme` is the single source for "what does this token resolve to right now."
- Because composables are theme-unaware (they just read tokens), adding a theme later needs no composable changes.

## The default theme

### Rule

The default theme is the baseline color scheme + typography + shapes + token object in `theme/`. Until another theme is added, it *is* the app's theme and every composable already consumes it through `MaterialTheme`.

## Follow the system color scheme

### Rule

Respect the OS light/dark setting: read `isSystemInDarkTheme()` and select the matching color scheme by default. A user override (if offered) takes precedence over the system value and is persisted (e.g. DataStore) and applied at startup before the first composition of themed content.

```kotlin
@Composable
fun AppTheme(darkTheme: Boolean = isSystemInDarkTheme(), content: @Composable () -> Unit) {
    val colors = if (darkTheme) DarkColors else LightColors
    MaterialTheme(colorScheme = colors, typography = AppTypography, shapes = AppShapes) {
        CompositionLocalProvider(LocalSpacing provides Spacing()) { content() }
    }
}
```

### Why

- Users expect an app to match their device's light/dark preference out of the box.

## Adding a theme (on request)

### How to apply

1. **Define a token-value set** — another `ColorScheme` (and any overridden typography/shapes) with the same shape as the default, overriding the values that change:

   ```kotlin
   val DarkColors = darkColorScheme(surface = Color(0xFF111111), onSurface = Color(0xFFF5F5F5), primary = … )
   ```

2. **Select it in `AppTheme`** — hold the active choice in state (seeded from persisted choice or `isSystemInDarkTheme()`), pass the matching scheme to `MaterialTheme`. Switching = setting that state.
3. **No composable changes.** A theme adds values, never markup. If a theme seems to need a composable to branch on the active theme, a missing token should carry the difference instead.

### Why

- Keeping themes as pure token-value sets means the composable tree stays theme-unaware — the biggest reason theming stays maintainable as themes multiply.

## Computed values that can't be tokens

A value computed from data (e.g. a score color interpolated between two hues) can't live in a static token set. Such a function takes the active color scheme as input and adjusts for contrast (e.g. clamp lightness on dark schemes). The composable reads the active scheme from `MaterialTheme.colorScheme` and passes it in.
