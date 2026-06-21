# Design tokens

Design tokens are the **single source of truth for every visual value** in the app — color, spacing, radius, typography, shadow/elevation, z-index, and the size-class thresholds. Components reference tokens, never raw values. This is what lets the whole app restyle (or [re-theme](theming.md)) from one place.

On mobile there is no CSS, so tokens are a **typed object** in `src/theme/`, consumed through a theme hook (`useTheme()`), not CSS custom properties.

## Core rule

### Rule

Never write a raw visual value in a component (`'#9B1B30'`, `padding: 13`, `fontSize: 17`, `zIndex: 50`). Use the token that names it, read from the theme. If a value you need has no token, add one — don't inline the literal.

```ts
// src/theme/tokens.ts — the single source
export const tokens = {
  colors:  { surface: '#FFFFFF', textPrimary: '#111111', accent: '#9B1B30', /* … */ },
  spacing: { xs: 4, sm: 8, md: 16, lg: 24, xl: 32 },
  radii:   { sm: 4, md: 8, full: 9999 },
  type:    { body: { fontSize: 16, lineHeight: 24 }, title: { fontSize: 22, lineHeight: 28 } },
  // …
} as const;

// in a component — read tokens, never raw values
const t = useTheme();
const styles = StyleSheet.create({
  card: { backgroundColor: t.colors.surface, padding: t.spacing.md, borderRadius: t.radii.md },
});
```

### Why

- **One change updates everywhere.** Adjusting `spacing.md` reflows the app; a hardcoded `16` doesn't.
- **Consistency for free** — a fixed scale prevents fifteen almost-identical greys or six almost-equal paddings.
- **Theming becomes possible** — because components reference tokens, swapping token values swaps the look without touching components (see [theming.md](theming.md)).

## Token categories

| Category | Shape | Notes |
| --- | --- | --- |
| Color | `colors.*` | semantic names (`surface`, `textPrimary`, `accent`), not raw hexes at call sites |
| Spacing | `spacing.*` | a single numeric scale (dp) |
| Radius | `radii.*` | corner radii |
| Typography | `type.*` | `{ fontSize, lineHeight, fontWeight, fontFamily }` per role |
| Shadow / elevation | `elevation.*` | see [Shadow and elevation](#shadow-and-elevation) |
| Z-index / elevation order | `z.*` | see [Stacking order](#stacking-order) |
| Size classes | `sizeClass` thresholds | the one source for phone/tablet (see [Size classes](#size-classes-one-source)) |

## Typography respects accessibility scaling

### Rule

Type tokens carry `fontSize`/`lineHeight`, but text must still honor the OS font-scale setting (Dynamic Type / font scale) rather than locking an absolute pixel size. Let text scale unless a hard constraint requires otherwise.

### Why

- Users who set a larger system font expect the app to follow; locking sizes breaks accessibility.

## Shadow and elevation

### Rule

A single set of elevation tokens encodes depth for **both platforms** — iOS shadow properties and Android `elevation` — under one name. Components pick an elevation token; they never set raw `shadowOffset`/`elevation` numbers.

```ts
elevation: { card: Platform.select({ ios: { shadowOpacity: 0.1, shadowRadius: 6, shadowOffset: { width: 0, height: 2 } }, android: { elevation: 3 } }) }
```

## Stacking order

### Rule

Stacking order is a **single ordered set of named z tokens** (RN `zIndex`, and `elevation` on Android where it affects stacking). Components use the token (`z.modal`, `z.toast`), never a raw number.

```ts
z: { base: 0, dropdown: 10, sticky: 20, overlay: 30, modal: 40, popover: 50, toast: 60 }
```

### Why

- Scattered raw `zIndex` values are the classic "why is this behind that?" bug. One ordered scale makes stacking reviewable in one place.

## Size classes (one source)

### Rule

Mobile doesn't use CSS breakpoints. Define the **phone/tablet (and orientation) thresholds once** in the token layer, and derive every size-reactive decision from that single definition via a hook over `useWindowDimensions()` — never re-hardcode width numbers in components. See [../patterns/responsiveness.md](../patterns/responsiveness.md).

```ts
export const sizeClass = { tabletMinWidth: 600 }; // one source; the hook reads this
```

### Why

- If layout and logic each keep their own width numbers, they drift. One source keeps them in agreement.

## How to add a token

1. Add the value to the token object in `src/theme/`.
2. If it's themeable, give it a value in each [theme](theming.md) variant.
3. Read it via `useTheme()` in components — never the raw value.
