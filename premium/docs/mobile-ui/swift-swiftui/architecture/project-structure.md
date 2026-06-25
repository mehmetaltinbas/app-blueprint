# Project structure (feature-first)

How the mobile source tree is organized at the top level: **one self-contained folder per feature** under `Features/`, each splitting `Views/` and `ViewModels/`, and a single `Shared/` for app-wide building blocks. For how a feature's files are split by kind, see [file-conventions.md](file-conventions.md).

## Feature-first, not type-first

### Rule

`Features/` is a **flat list of features** — one folder per feature, each owning its **Views** (screens + components), view models, utils, and types. App-wide building blocks live in `Shared/`. There is **no global `Components/` dump** spanning features, and **no global `Screens/` pile** — screens live with their feature.

```
Sources/
  Features/
    <FeatureA>/
      Views/                 # routed screens (PascalCaseScreen.swift) + presentational components
      ViewModels/            # this feature's ObservableObject view models
      Models/  Utils/  Enums/
    <FeatureB>/
      ...
  Shared/                    # cross-feature building blocks owned by no single feature
    Views/  ViewModels/  Modifiers/  Utils/  Enums/  Models/
  Theme/                     # design-token layer (see design-system/design-tokens.md)
  App.swift                  # @main App: root scene, environment (theme, i18n) + the NavigationStack
```

### Why

- **Everything for a feature is in one place** — a change touches `Features/<Feature>/`, not scattered global directories.
- **Deleting a feature is deleting a folder.**
- **Navigation lives with the screens it routes**, expressed through `NavigationStack`, so each feature stays self-contained while the route graph reads naturally.
- A contributor (or agent) finds a feature's screens and view models by name in one hop.

### How to apply

1. New feature → create `Features/<Feature>/` with `Views/` and `ViewModels/`.
2. Register its entry screen in the app's `NavigationStack` / navigation destination.
3. Add feature-local artifacts under the per-kind sub-folders ([file-conventions.md](file-conventions.md)).
4. Anything a *second* feature needs moves down to `Shared/` — revise the shared artifact there rather than forking (see [shared-module-usage.md](shared-module-usage.md)).

## Screens vs. components

### Rule

A **screen** is a routed destination pushed onto a `NavigationStack`; it owns its view model, data fetching, and composition. A **component** is a presentational `View` reused by screens. Screens live in `Features/<Feature>/Views/` (suffixed `Screen`/`View`); components in the same `Views/` folder (or `Shared/Views/` if cross-feature).

### Why

- Keeping the routed entrypoints separate from presentational pieces makes the feature's surface obvious and keeps components reusable across screens.

## `Shared/` — cross-feature only

### Rule

`Shared/` holds only building blocks used by **two or more features and owned by none**: shared primitive views (`PrimaryButton`, `Card`, `ScreenContainer`, …), shared view modifiers, shared view models, and shared utils. Feature-specific UI never lives here.

### Exceptions

- **Framework/platform directories** (`Resources/`, the Asset Catalog `Assets.xcassets`, `*.xcodeproj`/`Package.swift`) keep the structure Xcode/SwiftPM requires — they sit alongside `Features/` and `Shared/`.
- **Two different `Shared/`s.** This `Shared/` (cross-feature code *within* the mobile app) is distinct from a shared contract package holding cross-**app** contracts (the DTOs the mobile app shares with the API). See the [root README](../../../../../README.md) and [shared/README.md](../../../shared/README.md).
