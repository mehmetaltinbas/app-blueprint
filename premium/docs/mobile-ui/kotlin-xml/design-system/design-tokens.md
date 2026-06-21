# Design tokens

Design tokens are the **single source of truth for every visual value** — color, spacing, radius, typography, elevation. On Android they are **resources** (`colors.xml`, `dimens.xml`) surfaced through **theme attributes**; layouts and code reference them, never raw literals. This is what lets the whole app restyle (or [re-theme](theming.md)) from one place.

## Core rule

### Rule

Never write a raw visual value in a layout or in code (`#9B1B30`, `13dp`, `17sp`). Reference the token: `?attr/colorSurface`, `@dimen/space_md`, `@style/TextAppearance.App.Body`. If a value has no token, add one — don't inline the literal.

```xml
<!-- ✅ token references -->
<View
    android:background="?attr/colorSurface"
    android:padding="@dimen/space_md" />

<!-- ❌ raw values -->
<View android:background="#FFFFFF" android:padding="13dp" />
```

### Why

- **One change updates everywhere.** Editing `@dimen/space_md` reflows the app; a hardcoded `13dp` doesn't.
- **Consistency for free** — a fixed scale prevents fifteen near-identical greys or six near-equal paddings.
- **Theming becomes possible** — referencing `?attr/…` (theme attributes) means swapping the theme swaps the value without touching layouts (see [theming.md](theming.md)).

## Token layers

| Token kind | Where | Reference |
| --- | --- | --- |
| Raw color palette | `res/values/colors.xml` | `@color/red_700` (palette only) |
| Semantic color | theme attributes in `themes.xml` | `?attr/colorSurface`, `?attr/colorPrimary` |
| Spacing / radius / size | `res/values/dimens.xml` | `@dimen/space_md`, `@dimen/radius_md` |
| Typography | `TextAppearance` styles | `@style/TextAppearance.App.Title` |
| Elevation | `dimens.xml` | `@dimen/elevation_card` |

### Rule

Components reference **semantic** tokens (`?attr/colorSurface`), not the raw palette (`@color/red_700`) directly. The palette feeds the theme; the theme exposes semantic attributes; screens consume attributes. This indirection is what makes [theming](theming.md) and dark mode work.

## Typography uses `sp` and the type scale

### Rule

Text sizes come from `TextAppearance` styles measured in **`sp`** (scale-independent pixels), so text honors the user's font-size setting. Non-text dimensions use **`dp`**. Never size text in `dp`.

### Why

- `sp` respects accessibility font scaling; `dp` would lock text size and break it.

## Elevation and stacking

### Rule

Depth comes from named **elevation** tokens (`@dimen/elevation_card`) applied via `android:elevation`/Material elevation — not arbitrary per-view numbers. Stacking within a parent follows elevation/`translationZ`; keep an ordered set of elevation tokens rather than scattering raw values.

## How to add a token

1. Add the value to `colors.xml`/`dimens.xml` (or a `TextAppearance` style).
2. If it's a semantic color, expose it as a theme attribute and give it a value in each [theme](theming.md) (including `values-night/`).
3. Reference it via `@dimen/…`/`?attr/…` in layouts and code — never the raw value.
