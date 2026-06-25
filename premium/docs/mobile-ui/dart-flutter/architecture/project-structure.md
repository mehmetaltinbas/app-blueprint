# Project structure (feature-first)

How the mobile source tree is organized at the top level: **one self-contained folder per feature** under `lib/features/`, and a single `lib/shared/` for app-wide building blocks. For how a feature's files are split by kind, see [file-conventions.md](file-conventions.md).

## Feature-first, not type-first

### Rule

`lib/features/` is a **flat list of features** — one folder per feature, each owning its **presentation** (screens + widgets), **application** (state/notifiers), **domain**, and **data** layers. App-wide building blocks live in `lib/shared/`. There is **no global `widgets/` dump** spanning features, and **no global `screens/` pile** — screens live with their feature.

```
lib/
  features/
    <feature-a>/
      presentation/
        screens/             # routed, full-page widgets (PascalCaseScreen, file snake_case)
        widgets/             # presentational widgets for this feature
      application/           # this feature's notifiers / view-models (state)
      domain/                # entities, value objects, repository abstractions
      data/                  # repository implementations, data sources, DTOs
    <feature-b>/
      ...
  shared/                    # cross-feature building blocks owned by no single feature
    widgets/  state/  utils/  constants/  enums/  models/
  theme/                     # ThemeData + tokens classes (see design-system/design-tokens.md)
  main.dart                  # root: providers (theme, router, i18n) + the app + router
```

### Why

- **Everything for a feature is in one place** — a change touches `lib/features/<feature>/`, not scattered global directories.
- **Deleting a feature is deleting a folder.**
- **Routing is centralized** at the root (`main.dart` / a router config), so the app's route graph is readable in one place while each feature stays self-contained.
- A contributor (or agent) finds a feature's screens and widgets by name in one hop.

### How to apply

1. New feature → create `lib/features/<feature>/` with `presentation/screens/` and `presentation/widgets/`.
2. Register its screens in the app router at the root.
3. Add feature-local artifacts under the per-kind layers ([file-conventions.md](file-conventions.md)).
4. Anything a *second* feature needs moves down to `lib/shared/` — revise the shared artifact there rather than forking (see [shared-module-usage.md](shared-module-usage.md)).

## Screens vs. widgets

### Rule

A **screen** is a routed destination registered with the router; it owns data fetching (via notifiers), navigation, and composition. A **widget** is presentational and reused by screens. Screens live in `features/<feature>/presentation/screens/`; widgets in `features/<feature>/presentation/widgets/` (or `shared/widgets/` if cross-feature).

### Why

- Keeping the routed entrypoints separate from presentational pieces makes the feature's surface obvious and keeps widgets reusable across screens.

## `lib/shared/` — cross-feature only

### Rule

`lib/shared/` holds only building blocks used by **two or more features and owned by none**: shared primitive widgets (`AppButton`, `AppText`, `AppScaffold`, …), shared notifiers/providers, and shared utils. Feature-specific UI never lives here.

### Exceptions

- **Framework/platform directories** (native config like `ios/`, `android/`, `assets/`, generated `l10n/`) keep the structure the framework/tooling requires — they sit alongside `features/` and `shared/`.
- **Two different `shared/`s.** This `lib/shared/` (cross-feature code *within* the mobile app) is distinct from a shared contract package holding cross-**app** contracts (the DTOs the mobile app shares with the API). See the [root README](../../../../../README.md) and [shared/README.md](../../../shared/README.md).
