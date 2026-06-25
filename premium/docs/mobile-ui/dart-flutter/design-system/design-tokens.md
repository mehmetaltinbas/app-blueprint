# Design tokens

Design tokens are the **single source of truth for every visual value** in the app — color, spacing, radius, typography, elevation, z-order, and the size-class thresholds. Widgets reference tokens, never raw values. This is what lets the whole app restyle (or [re-theme](theming.md)) from one place.

On mobile there is no CSS, so tokens are a **Dart `ThemeData` plus typed tokens classes** in `lib/theme/`, consumed through `Theme.of(context)` and the tokens classes (`AppColors`, `AppSpacing`, `AppRadii`, `AppTextStyles`), not CSS custom properties.

## Core rule

### Rule

Never write a raw visual value in a widget (`Color(0xFF9B1B30)`, `padding: 13`, `fontSize: 17`, an ad-hoc stack index). Use the token that names it, read from the tokens class or `Theme.of(context)`. If a value you need has no token, add one — don't inline the literal.

```dart
// lib/theme/tokens.dart — the single source
class AppColors {
  static const surface = Color(0xFFFFFFFF);
  static const textPrimary = Color(0xFF111111);
  static const accent = Color(0xFF9B1B30);
}
class AppSpacing { static const xs = 4.0, sm = 8.0, md = 16.0, lg = 24.0, xl = 32.0; }
class AppRadii  { static const sm = 4.0, md = 8.0, full = 9999.0; }
class AppTextStyles {
  static const body  = TextStyle(fontSize: 16, height: 1.5);
  static const title = TextStyle(fontSize: 22, height: 1.27);
}

// in a widget — read tokens, never raw values
Container(
  padding: const EdgeInsets.all(AppSpacing.md),
  decoration: BoxDecoration(
    color: Theme.of(context).colorScheme.surface,
    borderRadius: BorderRadius.circular(AppRadii.md),
  ),
);
```

### Why

- **One change updates everywhere.** Adjusting `AppSpacing.md` reflows the app; a hardcoded `16` doesn't.
- **Consistency for free** — a fixed scale prevents fifteen almost-identical greys or six almost-equal paddings.
- **Theming becomes possible** — because widgets reference tokens (and `ThemeData`), swapping the active theme swaps the look without touching widgets (see [theming.md](theming.md)).

## Token categories

| Category | Shape | Notes |
| --- | --- | --- |
| Color | `AppColors.*` / `ColorScheme` | semantic names (`surface`, `textPrimary`, `accent`), not raw hexes at call sites |
| Spacing | `AppSpacing.*` | a single numeric scale (logical pixels) |
| Radius | `AppRadii.*` | corner radii |
| Typography | `AppTextStyles.*` / `TextTheme` | a `TextStyle` per role |
| Elevation | `AppElevation.*` | see [Elevation](#elevation) |
| Z-order | `AppZ.*` | see [Stacking order](#stacking-order) |
| Size classes | `AppSizeClass` thresholds | the one source for phone/tablet (see [Size classes](#size-classes-one-source)) |

## Typography respects accessibility scaling

### Rule

Type tokens carry `fontSize`/`height`, but text must still honor the OS text-scale setting (`MediaQuery.textScaler`) rather than locking an absolute pixel size. Let text scale unless a hard constraint requires otherwise.

### Why

- Users who set a larger system font expect the app to follow; locking sizes breaks accessibility.

## Elevation

### Rule

A single set of elevation tokens encodes depth under one name. Widgets pick an elevation token (passed to `Material`/`Card` `elevation` or a token-defined `BoxShadow`); they never set raw shadow/`elevation` numbers.

```dart
class AppElevation { static const flat = 0.0, card = 3.0, modal = 8.0; }
```

## Stacking order

### Rule

Stacking order is a **single ordered set of named z tokens** for overlay/`Stack` ordering. Widgets use the token (`AppZ.modal`, `AppZ.toast`), never a raw number.

```dart
class AppZ { static const base = 0, dropdown = 10, sticky = 20, overlay = 30, modal = 40, popover = 50, toast = 60; }
```

### Why

- Scattered raw stack indices are the classic "why is this behind that?" bug. One ordered scale makes stacking reviewable in one place.

## Size classes (one source)

### Rule

Mobile doesn't use CSS breakpoints. Define the **phone/tablet (and orientation) thresholds once** in the token layer, and derive every size-reactive decision from that single definition via `MediaQuery`/`LayoutBuilder` — never re-hardcode width numbers in widgets. See [../patterns/responsiveness.md](../patterns/responsiveness.md).

```dart
class AppSizeClass { static const tabletMinWidth = 600.0; } // one source; layout reads this
```

### Why

- If layout and logic each keep their own width numbers, they drift. One source keeps them in agreement.

## How to add a token

1. Add the value to the relevant tokens class (and `ThemeData`) in `lib/theme/`.
2. If it's themeable, give it a value in each [theme](theming.md) variant (e.g. light/dark `ColorScheme`).
3. Read it via `Theme.of(context)` or the tokens class in widgets — never the raw value.
