# Shared module usage

How to consume the app-wide building blocks under `lib/shared/` — widgets, notifiers/providers, utils, constants, enums, and theme extensions.

> `AppButton`, `AppText`, `AppScaffold`, `AppCard` below are illustrative names for *your* shared primitive widgets.

## Core rule: reuse the shared artifact

### Rule

**If a piece of UI or logic is already provided by the shared module, use that artifact — do not hand-roll your own.**

**And the reverse: when a new use of a shared artifact needs behavior it doesn't yet have, and that behavior would serve the artifact's other consumers too, revise the shared artifact itself.** Add the capability where every caller benefits (a new generic parameter, variant, or branch) rather than forking a local copy. Only keep the behavior local when it's genuinely specific to this one use and can't reasonably generalize — see [When a custom implementation is acceptable](#when-a-custom-implementation-is-acceptable).

The shared artifact is the **single source of truth** for its concern (styling via tokens, theming, accessibility, platform behavior). Re-implementing it inline forks that behavior, so a later change to the shared widget silently skips your copy and the UI drifts.

### Why

- One change to the shared widget updates every usage at once; forks don't get the fix.
- Consistent look, spacing, theming, touch targets, and platform behavior across the whole app for free.
- A shared `AppScaffold` wrapper centralizes cross-cutting concerns (safe-area insets, background token, keyboard handling) so every screen gets them without repeating boilerplate.

### When a custom implementation is acceptable

Only when the shared artifact genuinely cannot express the required behavior. Before forking, prefer in order:

1. **Use the artifact as-is.**
2. **Extend the artifact** with a new parameter/variant so every caller benefits. Keep it generic.
3. **Compose** the artifact inside your widget rather than replacing it.
4. **Fork inline** — last resort, with a short comment saying why the shared artifact didn't fit.

If you fork the same thing twice, push the behavior into the shared artifact instead.

## How to apply

- Building a button, text style, list row, card, or screen scaffold? Render the shared primitive instead of styling a raw `Container`/`Text`.
- Need shared logic (a theme reader, a safe-area helper, a formatter)? Import the shared provider/util rather than re-deriving it.
- The shared artifact is missing a capability you need? Extend it (per the order above) so the whole app gains it, then use it.
