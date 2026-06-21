# Shared module usage

How to consume the app-wide building blocks under `shared/` — base classes, custom views, extensions, and shared styles/resources.

> A shared `BaseFragment`, a `LoadingView`, a `PrimaryButton` style below are illustrative names for *your* shared building blocks.

## Core rule: reuse the shared artifact

### Rule

**If a piece of UI or logic is already provided by the shared module, use it — do not hand-roll your own.** This applies to shared custom views, base Fragment/ViewModel classes, common extensions, and shared styles in `themes.xml`/`styles.xml`.

**And the reverse: when a new use needs behavior the shared artifact lacks, and that behavior would serve its other consumers too, revise the shared artifact itself** — add the capability (a new style attribute, a base-class hook, a view property) where every caller benefits, rather than copying it locally. Keep behavior local only when it's genuinely specific to this one use — see [When a custom implementation is acceptable](#when-a-custom-implementation-is-acceptable).

The shared artifact is the **single source of truth** for its concern. Re-implementing it inline forks the behavior, so a later fix to the shared piece silently skips your copy.

### Why

- One change to a shared view/style updates every screen; forks don't get the fix.
- Consistent look, spacing, and behavior across the app for free; a shared `BaseFragment` centralizes cross-cutting concerns (insets, error handling) so each screen gets them without boilerplate.

### When a custom implementation is acceptable

Before forking, prefer in order:

1. **Use the shared view/style as-is.**
2. **Extend it** — add a styleable attribute or a base-class hook so every caller benefits.
3. **Compose** it inside your view rather than replacing it.
4. **Fork** — last resort, with a comment saying why the shared artifact didn't fit.

If you fork the same thing twice, push the behavior into the shared artifact instead.

## How to apply

- Building a button, list row, empty/loading state, or screen scaffold? Use the shared view or apply the shared style, instead of styling a raw `View`.
- Repeating layout? Extract it to a `view_<name>.xml` and pull it in with `<include>`.
- The shared artifact is missing something? Extend it (per above) so the whole app gains it.
