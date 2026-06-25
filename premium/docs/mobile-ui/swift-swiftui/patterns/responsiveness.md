# Responsiveness (adaptive layout)

How the UI adapts across phone and tablet sizes, orientations, densities, and devices. iOS has **no CSS media queries** — layout adapts through stacks, size classes, runtime geometry, and the safe-area API.

## Stack-first layout

### Rule

Lay out with **stacks** (`VStack`, `HStack`, `ZStack`) and let content size itself: prefer stacks, `Spacer`, `.frame(maxWidth: .infinity)`, and `.layoutPriority` over fixed point widths and heights. Reserve absolute dimensions for genuinely fixed elements (an icon, a hairline).

### Why

- Stack layouts reflow naturally across the wide range of device sizes; fixed frames clip or leave gaps on devices you didn't test.

## Size-reactive logic from one source

### Rule

When a layout must branch on size (e.g. a two-column iPad layout vs. one column on iPhone), read the current size through the system `horizontalSizeClass` environment value, or a `GeometryReader` width compared against the **single size-class threshold** defined in the token layer — never a width literal typed into the view. See [design-tokens.md › Size classes](../design-system/design-tokens.md#size-classes-one-source).

```swift
@Environment(\.horizontalSizeClass) private var hSizeClass
// or, when a precise width matters:
GeometryReader { proxy in
  let isTablet = proxy.size.width >= SizeClass.tabletMinWidth   // threshold from the token source
  // …
}
```

### Why

- The size class and `GeometryReader` update on rotation and split-screen/Slide Over; reading the shared threshold keeps every size decision consistent.

## Density and units

### Rule

Use SwiftUI's default **point units** for all sizing — the system scales them to the device's pixel density. Don't compute raw pixels. For crisp hairlines use `1 / UIScreen.main.scale` (or a hairline token); for raster images provide multiple densities (`@2x`/`@3x`) in the Asset Catalog, or prefer SF Symbols/vectors.

## Safe areas

### Rule

Respect device safe areas (notch/Dynamic Island, status bar, home indicator). Let content avoid these regions via the default safe-area behavior and `.safeAreaInset(edge:)` for pinned bars — through a shared `ScreenContainer` view — rather than hardcoding top/bottom padding.

### Why

- Hardcoded insets break across the many device shapes; the safe-area API reports the real values per device and orientation.

## Orientation

### Rule

Support the orientations your app declares. Because layout is stack-first and size-reactive (above), rotation is handled by the same size-class / `GeometryReader` path; avoid logic that assumes portrait dimensions.

## Device differences

### Rule

Where iPhone and iPad genuinely differ (column counts, sidebar vs. stack navigation, regular vs. compact size class), branch on the size class — ideally inside a **token** or a **shared view**, not scattered across screens.

### Why

- Centralizing device branches in tokens/shared views keeps feature code device-agnostic and consistent.

## Accessibility: honor Dynamic Type

### Rule

Let text follow the OS Dynamic Type setting (see [design-tokens.md](../design-system/design-tokens.md)); design layouts that tolerate larger text (wrapping, `ScrollView`, `ViewThatFits`) rather than clipping it.

## Keyboard

### Rule

Screens with text input handle the on-screen keyboard (SwiftUI's automatic keyboard avoidance, plus `.scrollDismissesKeyboard(_:)` / a tap-to-dismiss where appropriate) so inputs aren't covered.

## Testing checklist

- A small iPhone, a large iPhone, and an iPad — both orientations.
- Largest Dynamic Type setting — no clipped or overlapping text.
- Light and dark appearance — colors and elevation correct in both.
- A device with a notch/Dynamic Island/home indicator — content clears the safe areas.
