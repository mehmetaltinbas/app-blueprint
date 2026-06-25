# Shared module usage

How to consume the app-wide building blocks under `shared/` (and the `theme/` package) — composables, `Modifier` extensions, utils, constants.

> `AppButton`, `AppText`, `AppScreen`, `Card` below are illustrative names for *your* shared composables.

## Core rule: reuse the shared artifact

### Rule

**If a piece of UI or logic is already provided by the shared module, use that artifact — do not hand-roll your own.**

**And the reverse: when a new use of a shared artifact needs behavior it doesn't yet have, and that behavior would serve the artifact's other consumers too, revise the shared artifact itself.** Add the capability where every caller benefits (a new generic parameter, variant, or branch) rather than forking a local copy. Only keep the behavior local when it's genuinely specific to this one use and can't reasonably generalize — see [When a custom implementation is acceptable](#when-a-custom-implementation-is-acceptable).

The shared artifact is the **single source of truth** for its concern (styling via the theme, accessibility, touch targets, platform behavior). Re-implementing it inline forks that behavior, so a later change to the shared composable silently skips your copy and the UI drifts.

### Why

- One change to the shared composable updates every usage at once; forks don't get the fix.
- Consistent look, spacing, theming, touch targets, and behavior across the whole app for free.
- A shared `AppScreen` scaffold centralizes cross-cutting concerns (window insets / safe content, background token, top bar) so every screen gets them without repeating boilerplate.

### When a custom implementation is acceptable

Only when the shared artifact genuinely cannot express the required behavior. Before forking, prefer in order:

1. **Use the composable as-is.**
2. **Extend the composable** with a new parameter/variant so every caller benefits. Keep it generic; default the new parameter so existing call sites are unchanged.
3. **Compose** the shared composable inside your own rather than replacing it.
4. **Fork inline** — last resort, with a short comment saying why the shared composable didn't fit.

If you fork the same thing twice, push the behavior into the shared artifact instead.

## How to apply

- Building a button, text style, list row, card, or screen scaffold? Render the shared composable instead of styling a raw `Box`/`Text`.
- Need shared logic (a theme reader, a formatter, a `Modifier` extension)? Import the shared util/extension rather than re-deriving it.
- The shared artifact is missing a capability you need? Extend it (per the order above) so the whole app gains it, then use it.
