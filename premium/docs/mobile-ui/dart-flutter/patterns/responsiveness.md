# Responsiveness (adaptive layout)

How the UI adapts across phone and tablet sizes, orientations, densities, and platforms. Mobile has **no CSS media queries** — layout adapts through flex widgets, runtime metrics, and platform APIs.

## Flex-first layout

### Rule

Lay out with **flex widgets** (`Row`, `Column`, `Expanded`, `Flexible`, `Wrap`) and let content size itself: prefer `Expanded`/`Flexible` and intrinsic sizing over fixed pixel widths and heights. Reserve absolute dimensions for genuinely fixed elements (an icon, a hairline).

### Why

- Flex layouts reflow naturally across the wide range of mobile screen sizes; fixed widths clip or leave gaps on devices you didn't test.

## Size-reactive logic from one source

### Rule

When a layout must branch on size (e.g. a two-column tablet layout vs. one column on phones), read the current size through `MediaQuery.sizeOf(context)` or `LayoutBuilder` and compare against the **single size-class threshold** defined in the token layer — never a width literal typed into the widget. See [design-tokens.md › Size classes](../design-system/design-tokens.md#size-classes-one-source).

```dart
final width = MediaQuery.sizeOf(context).width;
final isTablet = width >= AppSizeClass.tabletMinWidth;   // threshold from the token source
```

### Why

- `MediaQuery`/`LayoutBuilder` update on rotation and split-screen; reading the shared threshold keeps every size decision consistent.

## Density and units

### Rule

Use Flutter's **logical pixels** (the `dp`-equivalent) for all sizing — the framework scales them to the device's pixel density. Don't compute raw physical pixels. For crisp hairlines use a single logical pixel divided by the device pixel ratio where needed; for images provide multiple resolutions via asset variants.

## Safe areas

### Rule

Respect device safe areas (notches, status bar, home indicator). Wrap screens so content avoids these regions — via `SafeArea` (ideally inside a shared `AppScaffold`) — rather than hardcoding top/bottom padding.

### Why

- Hardcoded insets break across the many device shapes; `SafeArea`/`MediaQuery.viewPadding` report the real values per device and orientation.

## Orientation

### Rule

Support the orientations your app declares. Because layout is flex-first and size-reactive (above), rotation is handled by the same `MediaQuery`/`LayoutBuilder` path (or `OrientationBuilder`); avoid logic that assumes portrait dimensions.

## Platform differences

### Rule

Where iOS and Android genuinely differ (elevation/shadows, ripple vs. opacity feedback, default fonts, scroll physics), branch with `Theme.of(context).platform` / `defaultTargetPlatform` — ideally inside a **token** or a **shared widget**, not scattered across screens.

### Why

- Centralizing platform branches in tokens/shared widgets keeps feature code platform-agnostic and consistent.

## Accessibility: honor text scaling

### Rule

Let text follow the OS text-scale setting (`MediaQuery.textScaler`; see [design-tokens.md](../design-system/design-tokens.md)); design layouts that tolerate larger text (wrapping, scrollable content) rather than clipping it.

## Keyboard

### Rule

Screens with text input handle the on-screen keyboard (the `Scaffold` `resizeToAvoidBottomInset` behavior / `MediaQuery.viewInsets`) so inputs aren't covered, and dismiss it on outside tap where appropriate.

## Testing checklist

- A small phone, a large phone, and a tablet — both orientations.
- Largest system text-scale setting — no clipped or overlapping text.
- iOS and Android — elevation, feedback, and safe areas correct on both.
- A device with a notch/home indicator — content clears the safe areas.
