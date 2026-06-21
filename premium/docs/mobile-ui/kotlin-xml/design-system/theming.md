# Theming

A **theme** is a complete set of values for the [design tokens](design-tokens.md), declared in `themes.xml`. Because layouts and code reference **theme attributes** (`?attr/colorSurface`) rather than raw values, the entire look is swappable by changing the active theme — without touching a single layout.

> The app ships with **one default theme** initially, plus a dark variant via `values-night/`. Additional themes (high-contrast, per-brand) are added **on the developer's request**. Nothing below assumes more than the default theme exists.

## The app theme defines token values

### Rule

The app's theme (in `res/values/themes.xml`, e.g. extending a Material `DayNight` theme) maps semantic attributes to concrete values: `colorPrimary`, `colorSurface`, `colorOnSurface`, etc. Screens reference these as `?attr/…`; they never reach the raw palette in `colors.xml`.

```xml
<!-- res/values/themes.xml -->
<style name="Theme.App" parent="Theme.Material3.DayNight">
    <item name="colorSurface">@color/surface_light</item>
    <item name="colorOnSurface">@color/on_surface_light</item>
</style>
```

### Why

- The theme is the single source for "what does this attribute resolve to right now," and the indirection (`?attr/…`) is what makes a swap affect the whole app at once.

## Dark mode via DayNight + `values-night/`

### Rule

Provide a dark variant by overriding the theme's values in `res/values-night/themes.xml` (and night colors in `values-night/colors.xml`). Use a `DayNight` parent and let the system toggle it; `AppCompatDelegate.setDefaultNightMode(MODE_NIGHT_FOLLOW_SYSTEM)` follows the device setting by default. A user override is persisted and applied at startup.

### Why

- Same layouts, two value sets — dark mode requires no per-screen branching because everything references `?attr/…`.

## Adding a theme (on request)

### How to apply

1. **Define a theme (or theme overlay)** with the same attributes and the new values.
2. **Apply it** — set it on the Activity (`setTheme(...)` before `setContentView`, or via the manifest), or switch night mode for DayNight. Recreate the Activity to apply at runtime.
3. **No layout changes.** A theme adds attribute values, never markup. If a screen seems to need to branch on the active theme, a missing semantic attribute should carry the difference instead.

### Why

- Keeping themes as pure attribute-value sets keeps screens theme-unaware — the biggest reason theming stays maintainable as themes multiply.

## Styles vs. themes

### Rule

A **theme** sets attributes resolved with `?attr/…` across a context (colors, default text appearance). A **style** is a reusable bundle of view attributes applied to one view (`style="@style/Widget.App.Button"`). Use styles for repeated view configuration; use the theme for app-wide token values that styles and layouts reference.
