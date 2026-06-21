# Responsiveness

General rules for making the UI work across mobile, tablet, and desktop viewports. Styling is described with **Tailwind CSS**, which is framework-agnostic — the same utility classes and responsive prefixes apply whether the components are written in React, Vue, Svelte, Angular, or plain HTML.

## Mobile-first

Write the base (unprefixed) styles for the smallest screen, then layer larger-screen overrides with breakpoint prefixes. Base utilities apply at every width; a prefixed utility (`md:`, `lg:`) only takes effect at that breakpoint and up. This keeps the small-screen layout the default and treats wider screens as progressive enhancement.

```
<!-- 1 column by default, 2 from md up, 3 from lg up -->
grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3
```

## Breakpoints

Breakpoints come from **one source** — the Tailwind theme config — and both the responsive utility prefixes and the JS breakpoint hook derive from it. Never hardcode a second copy of the pixel values in JS. See [design-tokens.md › Breakpoints](../design-system/design-tokens.md#breakpoints-one-source).

Tailwind's default breakpoints (min-width, mobile-first):

| Prefix | Min width | Typical target |
| ------ | --------- | -------------- |
| (none) | 0px       | mobile         |
| `sm:`  | 640px     | large phone    |
| `md:`  | 768px     | tablet         |
| `lg:`  | 1024px    | desktop        |
| `xl:`  | 1280px    | large desktop  |
| `2xl:` | 1536px    | extra-large    |

When a component needs to branch in *logic* (not just styling) on the current breakpoint, read it through a single breakpoint hook backed by a media-query match (not resize listeners), returning something like `{ breakpoint, isMobile, isTablet, isDesktop }`. Use CSS for layout; reserve the hook for the cases that genuinely need a JS decision.

## Let CSS own layout — don't compute sizes in state

Do **not** calculate layout widths in application state and apply them as fixed pixel widths — that defeats CSS responsiveness and forces re-layout through re-renders. Use fluid widths (`w-full`) and let the parent flex/grid container distribute space. Application state may still track a measured **height** where a layout genuinely needs one (e.g. via a resize observer), but sizing that CSS can express belongs in CSS.

## Fluid sizing over fixed sizing

- **Widths:** prefer `w-full` with a cap (`w-full max-w-md`) over a fixed `w-[Xpx]`, so elements shrink on small screens but don't sprawl on large ones.
- **No-shrink where needed:** items inside a horizontal scroll/flex row that must keep their size get `shrink-0`.
- **Spacing and type:** scale padding, gaps, and font sizes up at larger breakpoints (`p-4 md:p-6`, `text-base md:text-lg`) rather than fixing one value for all screens.
- **Media:** images and embeds use `max-w-full h-auto` so they never overflow their container.

## Grids and wrapping

- Grids step up column counts by breakpoint (`grid-cols-1 sm:grid-cols-2 lg:grid-cols-3`) instead of a fixed count.
- Rows of controls/buttons use `flex flex-wrap` so they wrap instead of overflowing on narrow screens.

## Overflow

The page should never scroll horizontally. Constrain wide children (give them their own bounded width or an internal `overflow-x-auto`) rather than letting them push the viewport. Cap full-screen overlays/modals to the viewport (`max-w-[90vw]`, `max-h-[90vh]`) so they never exceed the screen.

## Touch targets and interaction

- Interactive elements need a comfortable hit area on touch — aim for ~44px minimum (`min-h-11`, adequate padding).
- Enable horizontal touch panning on scrollable strips (`touch-pan-x`).
- Don't rely on hover-only affordances; ensure the same action is reachable by tap.
- Disable drag-reorder and other pointer-precise interactions on touch devices when they have no touch equivalent.

## Navigation that changes shape by breakpoint

A pattern like a sidebar that is **persistent on desktop** and a **fixed overlay drawer on mobile/tablet** is common. Keep one source of truth for its mode, derive that mode from the breakpoint hook, and make size-only behaviors (e.g. a drag-resize handle) no-ops in the collapsed/drawer mode. The principle generalizes: switch *structure* by breakpoint, not just styling, when the small-screen affordance is genuinely different.

## Testing checklist

Test at three representative widths using the browser's responsive/device mode:

| Width  | Target      | Expected behavior                                              |
| ------ | ----------- | ------------------------------------------------------------- |
| 320px  | Small phone | Single-column layout, no horizontal overflow, tappable targets |
| 768px  | Tablet      | Mid-density layout (e.g. 2-column grids), controls wrap        |
| 1440px | Desktop     | Full multi-column layout                                      |
