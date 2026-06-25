# Design tokens

Design tokens are the **single source of truth for every visual value** in the app — color, spacing, radius, typography, shadow/elevation, stacking order, and the size-class thresholds. Components reference tokens, never raw values. This is what lets the whole app restyle (or [re-theme](theming.md)) from one place.

On iOS there is no CSS, so tokens are a **Swift token layer** in `Theme/` — colors defined in the Asset Catalog and surfaced through a `Theme`, spacing/radii/typography as `static let` constants — consumed through `Theme` (and `@Environment` for the active theme), not CSS custom properties.

## Core rule

### Rule

Never write a raw visual value in a view (`Color(red: 0.6, …)`, `.padding(13)`, `.font(.system(size: 17))`, `.zIndex(50)`). Use the token that names it, read from the token layer. If a value you need has no token, add one — don't inline the literal.

```swift
// Theme/Tokens.swift — the single source
enum Spacing { static let xs: CGFloat = 4; static let sm: CGFloat = 8; static let md: CGFloat = 16; static let lg: CGFloat = 24; static let xl: CGFloat = 32 }
enum Radii   { static let sm: CGFloat = 4; static let md: CGFloat = 8; static let full: CGFloat = 9999 }
enum Typography { static let body = Font.body; static let title = Font.title2 }
// Colors live in Assets.xcassets and are surfaced via the Theme (see theming.md):
// Theme.color.surface, Theme.color.textPrimary, Theme.color.accent

// in a view — read tokens, never raw values
Card()
  .padding(Spacing.md)
  .background(theme.color.surface)
  .cornerRadius(Radii.md)
```

### Why

- **One change updates everywhere.** Adjusting `Spacing.md` reflows the app; a hardcoded `16` doesn't.
- **Consistency for free** — a fixed scale prevents fifteen almost-identical greys or six almost-equal paddings.
- **Theming becomes possible** — because views reference tokens, swapping token values swaps the look without touching views (see [theming.md](theming.md)).

## Token categories

| Category | Shape | Notes |
| --- | --- | --- |
| Color | `Theme.color.*` | semantic names (`surface`, `textPrimary`, `accent`) from the Asset Catalog, not raw `Color(...)` at call sites |
| Spacing | `Spacing.*` | a single numeric scale (`CGFloat` points) |
| Radius | `Radii.*` | corner radii |
| Typography | `Typography.*` | a `Font` per role |
| Shadow / elevation | `Elevation.*` | see [Shadow and elevation](#shadow-and-elevation) |
| Stacking order | `ZOrder.*` | see [Stacking order](#stacking-order) |
| Size classes | `SizeClass` thresholds | the one source for phone/tablet (see [Size classes](#size-classes-one-source)) |

## Typography respects accessibility scaling

### Rule

Type tokens are built from scalable `Font` styles (`.body`, `.title2`, or `.custom(_, size:relativeTo:)`), so text honors the OS **Dynamic Type** setting rather than locking an absolute point size. Let text scale unless a hard constraint requires otherwise.

### Why

- Users who set a larger system font expect the app to follow; locking sizes breaks accessibility.

## Shadow and elevation

### Rule

A single set of elevation tokens encodes depth under one name (a `.shadow(color:radius:x:y:)` configuration per level). Components pick an elevation token (via a shared modifier); they never set raw `radius`/offset numbers.

```swift
enum Elevation { static let card = ShadowStyle(radius: 6, y: 2, opacity: 0.1) } // applied through a shared .elevation(_:) modifier
```

## Stacking order

### Rule

Stacking order is a **single ordered set of named z tokens** (SwiftUI `.zIndex(_:)`). Components use the token (`ZOrder.modal`, `ZOrder.toast`), never a raw number.

```swift
enum ZOrder { static let base = 0.0; static let dropdown = 10.0; static let sticky = 20.0; static let overlay = 30.0; static let modal = 40.0; static let popover = 50.0; static let toast = 60.0 }
```

### Why

- Scattered raw `zIndex` values are the classic "why is this behind that?" bug. One ordered scale makes stacking reviewable in one place.

## Size classes (one source)

### Rule

iOS doesn't use CSS breakpoints. Define the **phone/tablet (and orientation) thresholds once** in the token layer, and derive every size-reactive decision from that single definition — via the system `horizontalSizeClass`/`verticalSizeClass` environment values, or a `GeometryReader` width compared against the shared threshold — never re-hardcode width numbers in components. See [../patterns/responsiveness.md](../patterns/responsiveness.md).

```swift
enum SizeClass { static let tabletMinWidth: CGFloat = 600 } // one source; layout reads this
```

### Why

- If layout and logic each keep their own width numbers, they drift. One source keeps them in agreement.

## How to add a token

1. Add the value to the token layer in `Theme/` (a `static let`, or a new color set in `Assets.xcassets`).
2. If it's themeable, give it a value in each [theme](theming.md) variant.
3. Read it via the token (`Spacing.*`, `Theme.color.*`) in views — never the raw value.
