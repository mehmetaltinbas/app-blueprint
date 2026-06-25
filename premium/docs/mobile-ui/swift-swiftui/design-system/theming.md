# Theming

A **theme** is a complete set of values for the [design tokens](design-tokens.md). Because views read tokens through the active `Theme` (and never raw values), the entire look is swappable by changing which token-value set the environment supplies — without touching a single view.

> The app ships with **one default theme** initially. Additional themes (dark, high-contrast, per-brand) are added **on the developer's request**. Nothing below assumes more than the default theme exists.

## Tokens are read from the environment

### Rule

Token values are supplied by a `Theme` injected into **`@Environment`** at the root of the app, and read in views via `@Environment(\.theme)`. There is no global `.dark` class (that's a web mechanism); on iOS the active theme is environment state.

```swift
// App.swift
WindowGroup {
  RootView()
    .environment(\.theme, activeTheme)
}

// any view
@Environment(\.theme) private var theme
// styling references theme.color.*, plus the static Spacing.*, Radii.*, …
```

### Why

- One environment value is the single source for "what does this token resolve to right now."
- Because views are theme-unaware (they just read tokens), adding a theme later needs no view changes.

## The default theme

### Rule

The default theme is the baseline token-value set in `Theme/`. Until another theme is added, it *is* the app's theme and every view already consumes it through `@Environment(\.theme)`.

## Follow the system color scheme

### Rule

Respect the OS light/dark setting: read `@Environment(\.colorScheme)` and select the matching theme by default. Color tokens defined in the Asset Catalog can also carry per-appearance values, so they adapt automatically. A user override (if offered) takes precedence over the system value and is persisted (e.g. `UserDefaults`/`@AppStorage`) and applied at startup before the first paint of themed content.

### Why

- Users expect an app to match their device's light/dark preference out of the box.

## Adding a theme (on request)

### How to apply

1. **Define a token-value set** — a second `Theme` value with the same shape as the default, overriding the values that change:

   ```swift
   let darkTheme = Theme(color: .init(surface: .surfaceDark, textPrimary: .textPrimaryDark, accent: lightTheme.color.accent))
   ```

2. **Select it in the environment** — hold the active theme in state (seeded from the persisted choice or `colorScheme`), inject it via `.environment(\.theme, …)`. Switching = setting that state.
3. **No view changes.** A theme adds values, never markup. If a theme seems to need a view to branch on the active theme, a missing token should carry the difference instead.

### Why

- Keeping themes as pure token-value sets means the view tree stays theme-unaware — the biggest reason theming stays maintainable as themes multiply.

## Computed values that can't be tokens

A value computed from data (e.g. a score color interpolated between two hues) can't live in a static token set. Such a utility takes the active theme as input and adjusts for contrast (e.g. clamp lightness on dark themes). The view reads the active theme from `@Environment(\.theme)` and passes it in.
