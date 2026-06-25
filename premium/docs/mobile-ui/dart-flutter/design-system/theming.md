# Theming

A **theme** is a complete set of values for the [design tokens](design-tokens.md), expressed as a Dart `ThemeData`. Because widgets read tokens through `Theme.of(context)` and the tokens classes and never raw values, the entire look is swappable by changing which `ThemeData` the app supplies — without touching a single widget.

> The app ships with **one default theme** initially. Additional themes (dark, high-contrast, per-brand) are added **on the developer's request**. Nothing below assumes more than the default theme exists.

## Tokens are read from the app's theme

### Rule

Token values are supplied as `ThemeData` at the root of the app (`MaterialApp.theme` / `darkTheme`), and read in widgets via `Theme.of(context)`. There is no global `.dark` class (that's a web mechanism); on mobile the active theme is the `ThemeData` resolved from `ThemeMode`.

```dart
// main.dart
MaterialApp(
  theme: lightTheme,
  darkTheme: darkTheme,
  themeMode: activeThemeMode,   // ThemeMode.system by default
  home: const RootScreen(),
);

// any widget
final scheme = Theme.of(context).colorScheme;
// styling references scheme.surface, AppSpacing.md, …
```

### Why

- One `ThemeData` is the single source for "what does this token resolve to right now."
- Because widgets are theme-unaware (they just read tokens), adding a theme later needs no widget changes.

## The default theme

### Rule

The default theme is the baseline `ThemeData` + tokens in `lib/theme/`. Until another theme is added, it *is* the app's theme and every widget already consumes it through `Theme.of(context)`.

## Follow the system color scheme

### Rule

Respect the OS light/dark setting: provide both `theme` and `darkTheme` and default `themeMode` to `ThemeMode.system` (which follows `MediaQuery.platformBrightness`). A user override (if offered) takes precedence over the system value and is persisted (e.g. `shared_preferences`) and applied at startup before the first paint of themed content.

### Why

- Users expect an app to match their device's light/dark preference out of the box.

## Adding a theme (on request)

### How to apply

1. **Define a `ThemeData`** — a second theme with the same token roles, overriding the values that change:

   ```dart
   final darkTheme = lightTheme.copyWith(
     colorScheme: lightTheme.colorScheme.copyWith(
       surface: const Color(0xFF111111),
       onSurface: const Color(0xFFF5F5F5),
     ),
   );
   ```

2. **Select it via `ThemeMode`** — hold the active mode in state (seeded from persisted choice or `ThemeMode.system`), pass it to `MaterialApp`. Switching = setting that state.
3. **No widget changes.** A theme adds values, never markup. If a theme seems to need a widget to branch on the active theme, a missing token should carry the difference instead.

### Why

- Keeping themes as pure `ThemeData`/token-value sets means the widget tree stays theme-unaware — the biggest reason theming stays maintainable as themes multiply.

## Computed values that can't be tokens

A value computed from data (e.g. a score color interpolated between two hues) can't live in a static `ThemeData`. Such a utility takes the active theme/brightness as input and adjusts for contrast (e.g. clamp lightness on dark themes). The widget reads the active theme from `Theme.of(context)` and passes it in.
