# Component conventions

How an individual component is authored. For how components and their support artifacts are split into files, see [file-conventions.md](file-conventions.md); for reusing shared components, see [shared-module-usage.md](shared-module-usage.md).

## One return statement per component

### Rule

A component has **a single return statement**, at the end of the component body, with conditional rendering expressed *inside* it where necessary (ternaries, short-circuits, or a value computed just above the return).

### Why

- One exit point makes the rendered output easy to locate — it's always at the bottom.
- Early/scattered returns hide branches and make it easy to miss a rendering path in review.

## One component per file — and nothing else in the file

### Rule

A component file holds **a single component and nothing else** — no constants, no helpers, no sibling components. The same one-artifact-per-file rule applies to every support file. This is the central granularity rule; it lives in full (with directories and naming) in [file-conventions.md](file-conventions.md).

## Extracting logic out of a component

### Rule

Extract logic out of a component based on **responsibility and reuse, not raw line count**. Pull a piece of logic into a reusable logic unit (hook/composable/store) or a utility when it:

- has a responsibility of its own (data fetching, business rules, derived state, side effects), distinct from rendering;
- is reused — or will plausibly be reused — by another component; or
- is involved enough that it obscures what the component actually renders.

### Why

- A long but purely presentational component can stay as one piece; a short piece of business or data logic is often worth extracting.
- Line count is a weak smell, never the trigger on its own. Forcing extraction at an arbitrary line threshold splits cohesive markup and scatters it for no benefit.

### How to apply

- Logic with its own responsibility → a `use<Name>` hook (see [file-conventions.md](file-conventions.md)).
- A pure transformation reused across files → a `*.util` function.
- Presentation that repeats → a shared component (see [shared-module-usage.md](shared-module-usage.md)).

## No hardcoded values

### Rule

Don't inline configurable or repeated literals (labels, sizes, option lists, thresholds). Use a constant or an enum instead.

### Why

- A named constant documents intent and gives the value one home to change.
- Enums keep a fixed set of options in sync across every component that renders them.
