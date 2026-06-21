# Component conventions

How an individual screen or component is authored. For how files are split, see [file-conventions.md](file-conventions.md); for reusing shared primitives, see [shared-module-usage.md](shared-module-usage.md).

## Screens vs. components

### Rule

A **screen** (`<Screen>` in `features/<feature>/screens/`) is a routed destination: it fetches data, reads navigation params, and composes components. A **component** (`<Component>` in `components/`) is presentational — it takes props and renders, with no data fetching or navigation.

### Why

- A screen that also renders deep presentation becomes untestable and unreusable. Keeping presentation in components lets the same component appear on many screens.

## One return statement per component

### Rule

A screen or component has **a single return statement**, at the end of the body, with conditional rendering expressed *inside* it (ternaries, short-circuits, or a value computed just above the return).

### Why

- One exit point makes the rendered tree easy to locate — always at the bottom.
- Scattered early returns hide branches and make a rendering path easy to miss in review.

## One component per file — and nothing else

### Rule

A component file holds **a single component and nothing else** — no constants, no helpers, no sibling components. The same one-artifact-per-file rule applies to every support file (the full rule lives in [file-conventions.md](file-conventions.md)).

## Extract logic by responsibility, not line count

### Rule

Pull logic out of a screen/component into a hook or utility when it has a responsibility of its own (data fetching, business rules, derived state, side effects), is reused, or obscures what the component renders. A long but purely presentational component can stay as one piece; a short piece of data/business logic is often worth extracting. Line count is a weak smell, never the trigger.

### How to apply

- Data fetching / business state → a `use<Name>` hook.
- A pure transformation reused across files → a `*.util.ts` function.
- Repeated presentation → a shared component (see [shared-module-usage.md](shared-module-usage.md)).

## No hardcoded values — styles come from tokens

### Rule

Don't inline raw style values (`#9B1B30`, `padding: 13`, `fontSize: 17`) or repeated literals (labels, option lists, thresholds). Pull visual values from the [design tokens](../design-system/design-tokens.md) and other literals into constants/enums. Define styles with `StyleSheet.create` referencing tokens, not inline objects with magic numbers.

### Why

- A named token/constant documents intent and gives the value one home to change.
- `StyleSheet.create` styles referencing tokens keep the whole app restyleable (and themeable) from one place; inline magic numbers fork the look.

### Exceptions

- A one-off layout value with no semantic meaning (e.g. a hairline `1`) may stay inline; anything that recurs or carries meaning becomes a token.
