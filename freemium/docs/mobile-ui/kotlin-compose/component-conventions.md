# Component conventions

How an individual screen or component is authored under Compose MVVM with unidirectional data flow. For how files are split, see [file-conventions.md](file-conventions.md).

## Screens vs. components, logic in the ViewModel

### Rule

A **screen** (`<Screen>` in `features/<feature>/ui/`) is a routed destination: it obtains its `<Feature>ViewModel`, collects its state, and forwards user events to the ViewModel. **All state and business logic live in the ViewModel** (or a use-case it calls). A **component** (`<Component>`) is presentational and reusable — it takes hoisted state and event lambdas as parameters and renders, with no data fetching, navigation, or ViewModel access.

### Why

- A composable full of logic is untestable (needs an instrumented device) and unreusable. A ViewModel is a plain class testable with JUnit.
- Configuration changes (rotation) re-run composition but keep the ViewModel — so state belongs there, not in the composable.

### How to apply

```kotlin
@Composable
fun <Screen>(viewModel: <Feature>ViewModel = hiltViewModel()) {
    val state by viewModel.state.collectAsStateWithLifecycle()
    <Feature>Content(state = state, onSubmit = viewModel::submit)   // state down, events up
}
```

## State hoisting and unidirectional data flow

### Rule

Prefer **stateless** components: state flows **down** as parameters and events flow **up** as lambdas. A reusable component does not own the state it displays — it is **hoisted** to the screen (or the ViewModel). Internal-only UI state may use `remember { mutableStateOf(…) }` locally, but anything the rest of the app cares about is hoisted.

### Why

- Hoisted, stateless components are reusable across screens, previewable, and testable in isolation — they're a pure function of their inputs.
- Unidirectional flow (state down, events up) makes the data path explicit.

## One composable renders one tree

### Rule

A composable describes **a single UI tree**. Express conditional rendering *inside* the body (an `if`/`when` over the state, or a value computed just above), not by branching the whole function into divergent shapes. Map a `sealed interface` of UI states to composables in one `when`.

### Why

- One render path makes the screen's possible states explicit and reviewable.

## One composable per file — and nothing else

### Rule

A composable file holds **a single public composable and nothing else** — no constants, no helpers, no sibling public composables. The same one-artifact-per-file rule applies to every support file (the full rule lives in [file-conventions.md](file-conventions.md)). A small `private` preview or sub-composable used only here may share the file.

## Side effects belong in the ViewModel or an effect API

### Rule

Don't run side effects (network calls, navigation, analytics, timers) directly in a composable body — composition can re-run any number of times. Trigger them from the ViewModel, or, when they must be tied to composition, use the effect APIs (`LaunchedEffect`, `DisposableEffect`, `rememberCoroutineScope`).

### Why

- A side effect in the body fires on every recomposition, causing duplicate calls and bugs. The ViewModel and effect APIs scope effects to the right lifecycle.

## Extract logic by responsibility, not line count

### Rule

Pull logic out of a composable into the ViewModel, a use-case, or a utility when it has a responsibility of its own (data fetching, business rules, derived state, side effects), is reused, or obscures what the composable renders. A long but purely presentational composable can stay as one piece; a short piece of data/business logic is often worth extracting. Line count is a weak smell, never the trigger.

## No hardcoded values — styles come from tokens

### Rule

Don't inline raw style values (`Color(0xFF9B1B30)`, `padding(13.dp)`, `fontSize = 17.sp`) or repeated literals (labels, option lists, thresholds). Read visual values from `MaterialTheme.colorScheme`/`MaterialTheme.typography` and your design tokens; pull other literals into constants/enums. User-facing text comes from `stringResource()`, never a literal.

### Why

- A named token/constant documents intent and gives the value one home to change.
- Reading tokens (not raw values) keeps the app restyleable and themeable; inline magic numbers fork the look.

### Exceptions

- A one-off structural value with no semantic meaning (a hairline `1.dp`, a grid column count of `2`) may stay inline or as a named constant; anything that recurs or carries meaning becomes a token/constant.
