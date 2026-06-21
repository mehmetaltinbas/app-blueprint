# Project structure (feature-first)

How the source tree is organized: **one self-contained unit per feature** — a Kotlin package (single-module app) or a Gradle module (multi-module app) — plus a single `shared/` for cross-feature code. For how files and resources are named, see [file-conventions.md](file-conventions.md).

## Feature-first, not layer-first

### Rule

Organize **by feature**, not by Android type. Each feature owns its screens (Fragments), views, adapters, and its ViewModel(s); its data lives behind a repository. There is **no global `fragments/` or `viewmodels/` package** spanning features.

Single-module layout (Kotlin packages under the app package):

```
app/src/main/
  java/com/<app>/
    features/
      <feature>/
        ui/                       # <Screen>Fragment.kt, custom views, RecyclerView adapters
        <Feature>ViewModel.kt
        data/                     # repository + data sources for this feature
      <other-feature>/
    shared/                       # cross-feature base classes, shared views, extensions, utils
    navigation/                   # NavHost setup, nav-graph wiring
  res/
    layout/                       # fragment_<feature>.xml, item_<x>.xml, view_<y>.xml
    values/                       # colors.xml, dimens.xml, themes.xml, strings.xml
    values-night/                 # dark-theme overrides
    drawable/  navigation/        # nav graph XML
```

For larger apps, promote each feature to a **Gradle module** (`:feature:<feature>`) with its own `src/main/java` and `res/`; `:shared` and `:core` modules hold cross-feature code.

### Why

- **Everything for a feature is in one place** — UI, ViewModel, and data, not scattered across type-named packages.
- **Deleting a feature is deleting a package/module.**
- **Navigation is centralized** so the route graph is readable in one place while features stay self-contained.

### How to apply

1. New feature → `features/<feature>/` with `ui/`, a `<Feature>ViewModel`, and `data/`.
2. Add its destination to the nav graph under `navigation/` (or the feature module's nav graph).
3. Name its resources with the feature prefix (`fragment_<feature>.xml`) — see [file-conventions.md](file-conventions.md).
4. Anything a *second* feature needs moves to `shared/` (or a `:shared`/`:core` module), never copied.

## Resources are global but named by feature

### Rule

In a single-module app, `res/` is shared across features, so **name resources with a feature/type prefix** (`fragment_billing.xml`, `item_invoice.xml`, `billing_title` string) to keep them grouped and collision-free. In multi-module apps, each feature module carries its own `res/`.

### Why

- A flat `res/layout/` becomes unnavigable without prefixes; prefixes recover feature grouping that the folder structure can't provide.

## `shared/` — cross-feature only

### Rule

`shared/` (package or `:shared` module) holds only code used by **two or more features and owned by none**: base Fragment/ViewModel classes, shared custom views, common extensions, and shared resources/styles. Feature-specific code never lives here.

### Exceptions

- **Two different `shared/`s.** This in-app `shared/` (cross-feature Android code) is distinct from the repository-level `shared/` module holding cross-**app** contracts (the DTOs the app shares with the API). See the [root README](../../../../../README.md) and [shared/README.md](../../../shared/README.md).
