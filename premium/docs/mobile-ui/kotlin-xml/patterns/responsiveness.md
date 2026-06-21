# Responsiveness (adaptive layout)

How the UI adapts across phone and tablet sizes, orientations, densities, and configuration changes. Android adapts through **flexible layouts**, **resource qualifiers**, and **density-independent units** — there are no CSS media queries.

## ConstraintLayout, flexible sizing

### Rule

Build screens with **ConstraintLayout** and flexible dimensions — `0dp` (match-constraint) with constraints, `wrap_content`, percentage guidelines/barriers — rather than fixed `dp` widths/heights. Reserve fixed sizes for genuinely fixed elements (an icon).

### Why

- Constraint-based, flexible layouts reflow across the huge range of Android screen sizes; fixed widths clip or leave gaps on devices you didn't test.

## Adapt with resource qualifiers

### Rule

Provide alternative resources via **configuration qualifiers** instead of branching in code: `layout-sw600dp/` for tablet layouts, `values-sw600dp/` for larger dimens, `-land` for landscape, `values-night/` for dark. The system selects the best match at runtime.

```
res/
  layout/fragment_billing.xml          # phone
  layout-sw600dp/fragment_billing.xml  # tablet (smallest width ≥ 600dp)
  values/dimens.xml
  values-sw600dp/dimens.xml            # larger spacing on tablets
```

### Why

- Qualifier-based resources keep adaptation declarative and out of screen code; the framework picks the right one per device.

## Density and units

### Rule

Size in **`dp`** (and **`sp`** for text); never raw pixels. Provide density-bucketed bitmaps (`mdpi`…`xxxhdpi`) or, preferably, **vector drawables** that scale to any density.

## Window insets (edge-to-edge)

### Rule

Handle system bars, notches, and the navigation bar via **`WindowInsets`** (apply insets as padding to the right views) rather than hardcoding top/bottom space. Centralize this in a shared base Fragment/`Screen` scaffold.

### Why

- Devices vary in cutout and system-bar size; reading insets gives the real values per device and orientation.

## Configuration changes

### Rule

State survives rotation and other config changes because it lives in the **ViewModel** (see [component-conventions.md](../architecture/component-conventions.md)), not the Fragment. Don't fight config changes with `android:configChanges` unless you have a specific reason; let the Fragment recreate and re-render from ViewModel state.

## RTL and font scaling

### Rule

Use `start`/`end` (not `left`/`right`) so layouts mirror for RTL locales (see [i18n.md](../architecture/i18n.md)), and size text in `sp` so it respects the user's font-scale setting; design layouts that tolerate larger text without clipping.

## Testing checklist

- A phone and a `sw600dp` tablet — both portrait and landscape.
- Largest system font size — no clipped or overlapping text.
- Light and dark (`values-night/`).
- An RTL locale — layout mirrors correctly.
- A device with a display cutout — content clears the insets.
