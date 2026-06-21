# Design tokens

Design tokens are the **single source of truth for every visual value** in the UI — color, spacing, radius, typography, shadow, z-index, breakpoint, motion. Components reference tokens, never raw values. This is what lets the whole app restyle (or [re-theme](theming.md)) from one place instead of a thousand scattered literals.

Tokens are declared as **CSS custom properties** and surfaced through **Tailwind CSS** so components consume them as utility classes (`bg-surface`, `gap-md`, `rounded-lg`, `z-dialog`).

## Core rule

### Rule

Never write a raw visual value in a component (`#9B1B30`, `13px`, `z-50`, `border-radius: 6px`). Use the token that names it. If the value you need has no token, add a token — don't inline the literal.

### Why

- **One change updates everywhere.** Adjusting the value of `--color-surface` or `--space-md` reflows the whole app; a hardcoded literal doesn't get the change.
- **Consistency for free.** A fixed palette/scale prevents the drift of fifteen almost-identical greys or six almost-equal paddings.
- **Theming becomes possible.** Because components reference tokens, swapping the token values swaps the look without touching components — see [theming.md](theming.md).

## Token categories

| Category | Token prefix | Example tokens |
| --- | --- | --- |
| Color | `--color-*` | `--color-surface`, `--color-text-primary`, `--color-accent` |
| Spacing | `--space-*` | `--space-xs`, `--space-sm`, `--space-md`, `--space-lg` |
| Radius | `--radius-*` | `--radius-sm`, `--radius-md`, `--radius-full` |
| Typography | `--font-*`, `--text-*` | `--font-sans`, `--text-sm`, `--text-base`, `--text-lg` |
| Shadow | `--shadow-*` | `--shadow-sm`, `--shadow-md` |
| Z-index | `--z-*` | see [Z-index scale](#z-index-scale) |
| Breakpoint | (see below) | `sm`, `md`, `lg`, `xl` |
| Motion | `--duration-*`, `--ease-*` | `--duration-fast`, `--ease-standard` |

Each category is a **small, named scale** — pick from the scale, don't invent off-scale one-offs.

## How to add a token

1. Add the custom property to the token layer (`:root`), with its value.
2. Register it with Tailwind (theme config) so a utility class exposes it.
3. Use the utility in components (`bg-<token>`, `p-<token>`, …) — never the raw value.
4. If the token is themeable, also give it a value in each theme override (see [theming.md](theming.md)).

## Breakpoints (one source)

### Rule

Breakpoints are defined **once**, in the Tailwind theme config, and **everything derives from that one definition** — the responsive utility prefixes (`sm:`, `md:`, `lg:`, …) *and* the JavaScript breakpoint hook used for logic-level decisions. Never hardcode a second copy of the pixel values in JS.

```
// the single breakpoint definition (Tailwind theme config)
screens = { sm: 640px, md: 768px, lg: 1024px, xl: 1280px, 2xl: 1536px }
```

The breakpoint hook reads these same values (imported from the config, not retyped) and returns `{ breakpoint, isMobile, isTablet, isDesktop }`. See [../patterns/responsiveness.md](../patterns/responsiveness.md).

### Why

If CSS and JS each keep their own breakpoint numbers, they drift: a layout switches at one width while the logic that depends on it switches at another. One source makes that impossible.

## Z-index scale

### Rule

Stacking order is a **single ordered set of named z-index tokens**. Components use the token (`z-dialog`, `z-toast`), never a raw number (`z-50`, `z-[999]`). New stacking contexts get a named slot in the scale, placed relative to the existing ones.

```
--z-base:      0     // normal flow
--z-dropdown:  1000  // menus, selects, popovers anchored to content
--z-sticky:    1100  // sticky headers / toolbars
--z-overlay:   1200  // full-screen dim/backdrop
--z-dialog:     1300  // dialogs above the overlay
--z-popover:   1400  // popovers/tooltips above dialogs
--z-toast:     1500  // transient notifications, always on top
```

### Why

- Raw z-index values scattered across components are the classic source of "why is this behind that?" bugs. A single ordered scale makes the stacking order reviewable in one place.
- Inserting a new layer is a deliberate edit to the scale, not a guess at a number bigger than whatever you happened to find nearby.

### How to apply

- Reach for the nearest existing token before adding a new one.
- If you must add a layer, give it a name and a value *between* the neighbours it belongs between, and document what it's for.
