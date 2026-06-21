# Theming

A **theme** is a complete set of values for the [design tokens](design-tokens.md). Because components read tokens through a theme hook and never raw values, the entire look is swappable by changing which token-value set the provider supplies — without touching a single component.

> The app ships with **one default theme** initially. Additional themes (dark, high-contrast, per-brand) are added **on the developer's request**. Nothing below assumes more than the default theme exists.

## Tokens are read from a theme provider

### Rule

Token values are supplied by a **theme provider/context** at the root of the app, and read in components via `useTheme()`. There is no global `.dark` class (that's a web mechanism); on mobile the active theme is provider state.

```tsx
// App.tsx
<ThemeProvider value={activeTheme}>
  <Navigation />
</ThemeProvider>

// any component
const t = useTheme();
// styles reference t.colors.*, t.spacing.*, …
```

### Why

- One provider is the single source for "what does this token resolve to right now."
- Because components are theme-unaware (they just read tokens), adding a theme later needs no component changes.

## The default theme

### Rule

The default theme is the baseline token-value set in `src/theme/`. Until another theme is added, it *is* the app's theme and every component already consumes it through `useTheme()`.

## Follow the system color scheme

### Rule

Respect the OS light/dark setting: read `useColorScheme()` and select the matching theme by default. A user override (if offered) takes precedence over the system value and is persisted (e.g. async storage) and applied at startup before the first paint of themed content.

### Why

- Users expect an app to match their device's light/dark preference out of the box.

## Adding a theme (on request)

### How to apply

1. **Define a token-value set** — a second object with the same shape as the default, overriding the values that change:

   ```ts
   export const darkTheme = { ...lightTheme, colors: { ...lightTheme.colors, surface: '#111111', textPrimary: '#F5F5F5' } };
   ```

2. **Select it in the provider** — hold the active theme in state (seeded from persisted choice or `useColorScheme()`), pass it to `ThemeProvider`. Switching = setting that state.
3. **No component changes.** A theme adds values, never markup. If a theme seems to need a component to branch on the active theme, a missing token should carry the difference instead.

### Why

- Keeping themes as pure token-value sets means the component tree stays theme-unaware — the biggest reason theming stays maintainable as themes multiply.

## Computed values that can't be tokens

A value computed from data (e.g. a score color interpolated between two hues) can't live in a static token set. Such a utility takes the active theme as input and adjusts for contrast (e.g. clamp lightness on dark themes). The component reads the active theme from `useTheme()` and passes it in.
