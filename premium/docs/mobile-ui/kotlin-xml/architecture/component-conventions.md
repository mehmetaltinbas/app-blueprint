# Component conventions

How an individual screen or view is authored under MVVM. For file/resource naming, see [file-conventions.md](file-conventions.md); for reusing shared views, see [shared-module-usage.md](shared-module-usage.md).

## Screens vs. views, logic in the ViewModel

### Rule

A **screen** (`<Screen>Fragment`) inflates its XML via ViewBinding, observes its ViewModel's state, and forwards user events to the ViewModel. **All state and business logic live in the ViewModel** (or a use-case it calls). A **view** (`<View>`) is presentational and reusable. The Fragment/Activity contains no business logic, no data access, and no formatting beyond binding state to views.

### Why

- A Fragment full of logic is untestable (needs an instrumented device) and unreusable. A ViewModel is a plain class testable with JUnit.
- Configuration changes (rotation) recreate the Fragment but keep the ViewModel — so state belongs there, not in the View.

### How to apply

```kotlin
class <Screen>Fragment : Fragment(R.layout.fragment_<feature>) {
    private val viewModel: <Feature>ViewModel by viewModels()
    // bind via ViewBinding, observe viewModel.state, forward clicks to viewModel
}
```

## State is observed, not pushed imperatively

### Rule

The screen renders from a single observable state (`StateFlow`/`LiveData`) exposed by the ViewModel and collected in one place. Avoid scattering imperative `view.visibility = …` calls across many callbacks; map state → UI in one render path.

### Why

- One render path makes the screen's possible states explicit and review-able, the same benefit the web docs get from "one return statement."

## No business logic in XML or the View layer

### Rule

XML describes layout only. Conditional content, formatting, and decisions happen in the ViewModel and are bound to views — never encoded as logic in the Fragment's view callbacks.

## No hardcoded values — use resources

### Rule

Never inline user-facing text, colors, or dimensions in code or XML. Reference resources: `@string/…` for text ([i18n.md](i18n.md)), `@color/…`/`?attr/…` for color, `@dimen/…` for sizes ([design-tokens.md](../design-system/design-tokens.md)). Magic literals in `.kt` or layout XML are a smell.

### Why

- Resources are the single source for copy and visual values, enabling translation, theming, and density/size adaptation without touching screens.

### Exceptions

- A structural constant with no semantic meaning (a `RecyclerView` span count of `2`) may be a named constant in code; anything user-visible or themeable is a resource.
