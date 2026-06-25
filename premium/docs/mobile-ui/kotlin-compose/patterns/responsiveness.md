# Responsiveness (adaptive layout)

How the UI adapts across phone and tablet sizes, orientations, densities, and configurations. Compose has **no CSS media queries** — layout adapts through flexible composables, runtime constraints, `WindowSizeClass`, and platform APIs.

## Flexible-first layout

### Rule

Lay out with the **flexible composables** (`Column`, `Row`, `Box`) and let content size itself: prefer `Modifier.weight(…)`, `fillMaxWidth()`/`fillMaxSize()`, and `Arrangement.spacedBy(…)` over fixed `Dp` widths and heights. Reserve absolute dimensions for genuinely fixed elements (an icon, a hairline).

### Why

- Weight/fill layouts reflow naturally across the wide range of mobile screen sizes; fixed widths clip or leave gaps on devices you didn't test.

## Size-reactive logic from one source

### Rule

When a layout must branch on size (e.g. a two-pane tablet layout vs. one column on phones), read the current size through `WindowSizeClass` (or `BoxWithConstraints`'s `maxWidth`) and compare against the **single size-class threshold** defined in the token layer — never a width literal typed into the composable. See [design-tokens.md › Size classes](../design-system/design-tokens.md#size-classes-one-source).

```kotlin
BoxWithConstraints {
    val isTablet = maxWidth >= SizeClass.tabletMinWidth   // threshold from the token source
    if (isTablet) TwoPane() else SinglePane()
}
```

### Why

- `WindowSizeClass`/`BoxWithConstraints` recompute on rotation and split-screen; reading the shared threshold keeps every size decision consistent.

## Density and units

### Rule

Use Compose's **density-independent units** — `Dp` for sizing, `sp` for text — and let the platform scale them to the device's pixel density. Don't compute raw pixels. For a crisp hairline use `Dp.Hairline` / `1.dp`; for images provide density-appropriate resources or vector drawables.

## Window insets / safe content

### Rule

Respect device safe areas (status bar, navigation bar, notch, IME). Use the **`WindowInsets`** APIs (`Modifier.safeContentPadding()`, `Modifier.systemBarsPadding()`, `Scaffold`'s `contentPadding`, or a shared `AppScreen` scaffold built on insets) — rather than hardcoding top/bottom padding.

### Why

- Hardcoded insets break across the many device shapes; the `WindowInsets` API reports the real values per device and orientation.

## Orientation and configuration changes

### Rule

Support the orientations your app declares. Because layout is flexible and size-reactive (above), rotation is handled by the same `WindowSizeClass`/`BoxWithConstraints` path. **Survive configuration changes by keeping state in the ViewModel** (and `rememberSaveable` for transient UI state) — never assume portrait dimensions, and never store screen state where a config change would drop it.

### Why

- A rotation re-runs composition; state in the ViewModel (and saved instance state) persists across it, so the screen restores instead of resetting.

## Platform/form-factor differences

### Rule

Where behavior genuinely differs by form factor (a navigation rail on tablets vs. a bottom bar on phones), branch on `WindowSizeClass` — ideally inside a **shared composable** or the navigation layer, not scattered across screens.

### Why

- Centralizing form-factor branches in shared composables keeps feature code layout-agnostic and consistent.

## Accessibility: honor font scaling

### Rule

Let text follow the OS font-scale setting (`sp` type tokens; see [design-tokens.md](../design-system/design-tokens.md)); design layouts that tolerate larger text (wrapping, scrollable content via `verticalScroll`/`LazyColumn`) rather than clipping it.

## Keyboard (IME)

### Rule

Screens with text input handle the on-screen keyboard so inputs aren't covered — use `Modifier.imePadding()` (or `imeNestedScroll`) and `WindowInsets.ime` — and dismiss it on outside tap where appropriate.

## Testing checklist

- A small phone, a large phone, and a tablet — both orientations.
- Largest system font-scale setting — no clipped or overlapping text.
- A device with a notch / gesture navigation — content clears the safe areas / window insets.
- A rotation mid-flow — screen state survives (it lives in the ViewModel).
