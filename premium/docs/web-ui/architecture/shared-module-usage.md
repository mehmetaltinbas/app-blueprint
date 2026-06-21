# Shared module usage

How to consume the app-wide building blocks under the shared root (`shared/`) — components, hooks, utils, constants, enums.

## Core rule: reuse the shared artifact

### Rule

**If a piece of UI or logic is already provided by the shared module, use that artifact — do not hand-roll your own.**

**And the reverse: when a new use of a shared artifact needs behavior it doesn't yet have, and that behavior would serve the artifact's other consumers too, revise the shared artifact itself.** Add the capability where every caller benefits (a new generic prop, option, or branch) rather than forking a local copy or stamping out a parallel component. Only keep the behavior local when it is genuinely specific to this one use and cannot reasonably generalize — see [When a custom implementation is acceptable](#when-a-custom-implementation-is-acceptable).

The shared artifact is the **single source of truth** for its concern (styling, theming, responsiveness, accessibility, behavior). Re-implementing it inline forks that behavior, so a later change to the shared component silently skips your copy and the UI drifts out of sync.

> Rule of thumb: **if the shared module supports what you're building, render the shared artifact. Re-implement inline only for the minority of cases that genuinely need behavior the shared artifact does not — and cannot reasonably — provide.**

### Why

- One change to the shared component updates every usage at once; forks don't get the fix.
- Consistent look, spacing, theming, and responsiveness across the whole app for free.
- Less code to read and maintain; a contributor recognizes a shared primitive instantly.
- Aligns with DRY and "composition over inheritance" in [design-principles.md](design-principles.md).

### When a custom implementation is acceptable

Only when the shared artifact genuinely cannot express the required behavior — and this should be the rare exception, not the default. Before forking, prefer in order:

1. **Use the artifact as-is.**
2. **Extend the artifact** with a new prop so every caller benefits. Keep the prop generic.
3. **Compose** the artifact inside your component rather than replacing it.
4. **Fork inline** — last resort, and leave a short comment saying why the shared artifact didn't fit.

If you find yourself forking the same thing twice, that's a signal to push the behavior into the shared artifact instead.

## How to apply

- Building a button, input, dialog, menu, etc.? Render the shared primitive instead of styling a new element.
- Need shared logic (a breakpoint reader, a formatter, a fetch-and-cache hook)? Import the shared hook/util rather than re-deriving it.
- The shared artifact is missing a capability you need? Extend it (per the order above) so the whole app gains it, then use it.
