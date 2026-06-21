# Responsiveness (adaptive layout)

How the UI adapts across phone and tablet sizes, orientations, densities, and platforms. Mobile has **no CSS media queries** — layout adapts through flexbox, runtime dimensions, and platform APIs.

## Flex-first layout

### Rule

Lay out with **flexbox** (React Native's default) and let content size itself: prefer `flex`, `flexDirection`, `gap`, and percentage/`flex` sizing over fixed pixel widths and heights. Reserve absolute dimensions for genuinely fixed elements (an icon, a hairline).

### Why

- Flex layouts reflow naturally across the wide range of mobile screen sizes; fixed widths clip or leave gaps on devices you didn't test.

## Size-reactive logic from one source

### Rule

When a layout must branch on size (e.g. a two-column tablet layout vs. one column on phones), read the current size through `useWindowDimensions()` and compare against the **single size-class threshold** defined in the token layer — never a width literal typed into the component. See [design-tokens.md › Size classes](../design-system/design-tokens.md#size-classes-one-source).

```tsx
const { width } = useWindowDimensions();
const isTablet = width >= sizeClass.tabletMinWidth;   // threshold from the token source
```

### Why

- `useWindowDimensions()` updates on rotation and split-screen; reading the shared threshold keeps every size decision consistent.

## Density and units

### Rule

Use React Native's default **density-independent units** (dp) for all sizing — the platform scales them to the device's pixel density. Don't compute raw pixels. For crisp hairlines use `StyleSheet.hairlineWidth`; for images provide multiple densities.

## Safe areas

### Rule

Respect device safe areas (notches, status bar, home indicator). Wrap screens so content avoids these regions — via a shared `Screen` component built on the safe-area insets — rather than hardcoding top/bottom padding.

### Why

- Hardcoded insets break across the many device shapes; the safe-area API reports the real values per device and orientation.

## Orientation

### Rule

Support the orientations your app declares. Because layout is flex-first and size-reactive (above), rotation is handled by the same `useWindowDimensions()` path; avoid logic that assumes portrait dimensions.

## Platform differences

### Rule

Where iOS and Android genuinely differ (shadows vs. elevation, ripple vs. opacity feedback, default fonts), branch with `Platform.select` / `Platform.OS` — ideally inside a **token** or a **shared component**, not scattered across screens.

### Why

- Centralizing platform branches in tokens/shared components keeps feature code platform-agnostic and consistent.

## Accessibility: honor font scaling

### Rule

Let text follow the OS font-scale setting (see [design-tokens.md](../design-system/design-tokens.md)); design layouts that tolerate larger text (wrapping, scrollable content) rather than clipping it.

## Keyboard

### Rule

Screens with text input handle the on-screen keyboard (e.g. `KeyboardAvoidingView` / an equivalent) so inputs aren't covered, and dismiss it on outside tap where appropriate.

## Testing checklist

- A small phone, a large phone, and a tablet — both orientations.
- Largest system font-scale setting — no clipped or overlapping text.
- iOS and Android — shadows/elevation, feedback, and safe areas correct on both.
- A device with a notch/home indicator — content clears the safe areas.
