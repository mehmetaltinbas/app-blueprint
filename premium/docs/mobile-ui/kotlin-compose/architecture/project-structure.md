# Project structure (feature-first)

How the source tree is organized: **one self-contained unit per feature** — a Kotlin package (single-module app) or a Gradle module (multi-module app) — plus a single `shared/` for cross-feature code and a centralized `navigation/`. For how a feature's files are split by kind, see [file-conventions.md](file-conventions.md).

## Feature-first, not layer-first

### Rule

Organize **by feature**, not by Compose/Android type. Each feature owns its screen composables, reusable components, and its ViewModel(s); its data lives behind a repository. There is **no global `screens/` or `viewmodels/` package** spanning features, and **no global component dump**.

Single-module layout (Kotlin packages under the app package):

```
app/src/main/
  java/com/<app>/
    features/
      <feature>/
        ui/                       # <Screen>.kt (routed composables), <Component>.kt (reusable composables)
        <Feature>ViewModel.kt     # state + logic, exposes StateFlow / Compose state
        data/                     # repository + data sources for this feature
      <other-feature>/
    shared/                       # cross-feature composables, Modifier extensions, extensions, utils
    theme/                        # MaterialTheme: color schemes, typography, shapes, design tokens
    navigation/                   # NavHost, route definitions, nav-graph wiring (Navigation-Compose)
    App.kt                        # root: providers (theme, DI) + the NavHost
  res/
    values/                       # strings.xml (copy), plus any drawable/font resources
    values-night/                 # dark-specific resource overrides (rare; colors live in theme/)
```

For larger apps, promote each feature to a **Gradle module** (`:feature:<feature>`) with its own `src/main/java`; `:shared` and `:core` modules hold cross-feature code.

### Why

- **Everything for a feature is in one place** — UI composables, ViewModel, and data, not scattered across type-named packages.
- **Deleting a feature is deleting a package/module.**
- **Navigation is centralized** in `navigation/`, so the app's route graph is readable in one place while each feature stays self-contained.
- A contributor (or agent) finds a feature's screens and components by name in one hop.

### How to apply

1. New feature → `features/<feature>/` with `ui/`, a `<Feature>ViewModel`, and `data/`.
2. Register its screen composable as a destination in the `NavHost` under `navigation/`.
3. Add feature-local artifacts under their per-kind sub-packages ([file-conventions.md](file-conventions.md)).
4. Anything a *second* feature needs moves to `shared/` (or a `:shared`/`:core` module) — revise the shared artifact there rather than forking (see [shared-module-usage.md](shared-module-usage.md)).

## Screens vs. components

### Rule

A **screen** (`<Screen>`) is a routed destination registered in the `NavHost`; it obtains its ViewModel, collects state, and dispatches events. A **component** (`<Component>`) is a reusable, ideally stateless composable that takes hoisted state + event lambdas and renders. Screens live in `features/<feature>/ui/` alongside the components they compose; cross-feature components live in `shared/`.

### Why

- Keeping the routed entrypoints separate from reusable, stateless composables makes the feature's surface obvious and keeps components reusable across screens.

## `shared/` — cross-feature only

### Rule

`shared/` (package or `:shared` module) holds only building blocks used by **two or more features and owned by none**: shared composables (`AppButton`, `AppText`, an `AppScreen` scaffold, …), shared `Modifier` extensions, shared hooks-equivalent helpers, and shared utils. Feature-specific UI never lives here. The `theme/` package (the `MaterialTheme` + tokens) is likewise app-wide.

### Exceptions

- **Framework/platform directories** (`navigation/`, `theme/`, native config like `androidMain`, `res/`) keep the structure the framework/tooling requires — they sit alongside `features/` and `shared/`.
- **Two different `shared/`s.** This in-app `shared/` (cross-feature Compose code *within* the mobile app) is distinct from a shared contract package holding cross-**app** contracts (the DTOs the app shares with the API). See the [root README](../../../../../README.md) and [shared/README.md](../../../shared/README.md).
