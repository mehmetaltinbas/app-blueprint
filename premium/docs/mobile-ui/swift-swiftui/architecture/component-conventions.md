# Component conventions

How an individual screen or component is authored. For how files are split, see [file-conventions.md](file-conventions.md); for reusing shared primitives, see [shared-module-usage.md](shared-module-usage.md).

## Screens vs. components

### Rule

A **screen** (`<Screen>` in `Features/<Feature>/Views/`) is a routed destination: it owns a `<Screen>ViewModel` (`@StateObject`), fetches data, reads navigation state, and composes components. A **component** (`<Component>` in `Views/`) is presentational — it takes its inputs as `let` properties (or `@Binding`) and renders, with no data fetching or navigation.

### Why

- A screen that also renders deep presentation becomes untestable and unreusable. Keeping presentation in components lets the same component appear on many screens.

## One body per view

### Rule

A screen or component exposes **a single `body`**, and conditional rendering is expressed *inside* it (`if`/`switch` in a `@ViewBuilder`, ternaries, or a value computed in a small private computed property just above `body`). Don't fan presentation out across multiple returning methods that each emit a different root.

### Why

- One `body` makes the rendered tree easy to locate — always the view's single entry point.
- Scattered branch-returning helpers hide branches and make a rendering path easy to miss in review.

## One type per file — and nothing else

### Rule

A view file holds **a single `View` type and nothing else** — no extra constants, no free helpers, no sibling views. The same one-type-per-file rule applies to every support file (the full rule lives in [file-conventions.md](file-conventions.md)).

## Extract logic by responsibility, not line count

### Rule

Pull logic out of a screen/component into a **view model** or utility when it has a responsibility of its own (data fetching, business rules, derived state, side effects), is reused, or obscures what the view renders. A long but purely presentational `body` can stay as one piece; a short piece of data/business logic is often worth extracting. Line count is a weak smell, never the trigger.

### How to apply

- Data fetching / business state → a `<Screen>ViewModel: ObservableObject` with `@Published` state.
- A pure transformation reused across files → a function in a `*Formatter`/`*Utils` type.
- Repeated presentation → a shared view or view modifier (see [shared-module-usage.md](shared-module-usage.md)).

## No hardcoded values — styles come from tokens

### Rule

Don't inline raw style values (`Color(red: 0.6, ...)`, `.padding(13)`, `.font(.system(size: 17))`) or repeated literals (labels, option lists, thresholds). Pull visual values from the [design tokens](../design-system/design-tokens.md) and other literals into enums/constants. Read tokens (`Theme.spacing.md`, `Theme.color.surface`), not magic numbers, inside modifiers.

### Why

- A named token/constant documents intent and gives the value one home to change.
- Reading tokens keeps the whole app restyleable (and themeable) from one place; inline magic numbers fork the look.

### Exceptions

- A one-off layout value with no semantic meaning (e.g. a hairline `1`) may stay inline; anything that recurs or carries meaning becomes a token.
