# Component conventions

How an individual screen or widget is authored. For how files are split, see [file-conventions.md](file-conventions.md); for reusing shared primitives, see [shared-module-usage.md](shared-module-usage.md).

## Screens vs. widgets

### Rule

A **screen** (`<Screen>` in `features/<feature>/presentation/screens/`) is a routed destination: it reads state from notifiers, reads navigation arguments, and composes widgets. A **widget** (`<Component>` in `presentation/widgets/`) is presentational — it takes constructor parameters and renders, with no data fetching or navigation.

### Why

- A screen that also renders deep presentation becomes untestable and unreusable. Keeping presentation in widgets lets the same widget appear on many screens.

## One build method per widget

### Rule

A screen or widget exposes its rendered tree through **a single `build` method** that ends in one returned widget tree, with conditional rendering expressed *inside* it (ternaries, `if`-collection elements, or a value computed just above the return). Don't scatter `return`s across multiple early-exit branches in `build`.

### Why

- One exit point makes the rendered tree easy to locate — always at the bottom of `build`.
- Scattered early returns hide branches and make a rendering path easy to miss in review.

## One widget per file — and nothing else

### Rule

A widget file holds **a single public widget and nothing else** — no top-level constants, no helper functions, no sibling widgets. The same one-artifact-per-file rule applies to every support file (the full rule lives in [file-conventions.md](file-conventions.md)).

## Extract logic by responsibility, not line count

### Rule

Pull logic out of a screen/widget into a notifier or utility when it has a responsibility of its own (data fetching, business rules, derived state, side effects), is reused, or obscures what the widget renders. A long but purely presentational widget can stay as one piece; a short piece of data/business logic is often worth extracting. Line count is a weak smell, never the trigger.

### How to apply

- Data fetching / business state → a notifier/view-model watched via a provider.
- A pure transformation reused across files → a function in a `*_util.dart` file.
- Repeated presentation → a shared widget (see [shared-module-usage.md](shared-module-usage.md)).

## No hardcoded values — styles come from tokens

### Rule

Don't inline raw style values (`Color(0xFF9B1B30)`, `padding: 13`, `fontSize: 17`) or repeated literals (labels, option lists, thresholds). Pull visual values from the [design tokens](../design-system/design-tokens.md) (`Theme.of(context)` / the tokens classes) and other literals into constants/enums. Build styling from tokens, not literal numbers and hex codes scattered through `build`.

### Why

- A named token/constant documents intent and gives the value one home to change.
- Reading from `Theme.of(context)` and the tokens classes keeps the whole app restyleable (and themeable) from one place; inline magic numbers fork the look.

### Exceptions

- A one-off layout value with no semantic meaning (e.g. a hairline `1`) may stay inline; anything that recurs or carries meaning becomes a token.
