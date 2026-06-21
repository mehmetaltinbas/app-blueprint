# Project structure (feature-first)

How the mobile source tree is organized at the top level: **one self-contained folder per feature** under `src/features/`, a dedicated `src/navigation/` tree, and a single `src/shared/` for app-wide building blocks. For how a feature's files are split by kind, see [file-conventions.md](file-conventions.md).

## Feature-first, not type-first

### Rule

`src/features/` is a **flat list of features** — one folder per feature, each owning its **screens**, components, hooks, state, utils, and types. App-wide building blocks live in `src/shared/`. There is **no global `components/` dump** spanning features, and **no global `screens/` pile** — screens live with their feature.

```
src/
  features/
    <feature-a>/
      screens/               # routed, full-page components (PascalCaseScreen.tsx)
      components/             # presentational components for this feature
      hooks/                 # this feature's hooks
      utils/  constants/  enums/  types/
      state/                 # feature-local store slice, if any
    <feature-b>/
      ...
  navigation/                # navigators, route names, linking config (React Navigation)
  shared/                    # cross-feature building blocks owned by no single feature
    components/  hooks/  utils/  constants/  enums/  types/
  theme/                     # design-token object(s) (see design-system/design-tokens.md)
  App.tsx                    # root: providers (theme, navigation, i18n) + the navigator
```

### Why

- **Everything for a feature is in one place** — a change touches `src/features/<feature>/`, not scattered global directories.
- **Deleting a feature is deleting a folder.**
- **Navigation is centralized** in `src/navigation/`, so the app's route graph is readable in one place while each feature stays self-contained.
- A contributor (or agent) finds a feature's screens and components by name in one hop.

### How to apply

1. New feature → create `src/features/<feature>/` with `screens/` and `components/`.
2. Register its screens in the relevant navigator under `src/navigation/`.
3. Add feature-local artifacts under the per-kind sub-folders ([file-conventions.md](file-conventions.md)).
4. Anything a *second* feature needs moves down to `src/shared/` — revise the shared artifact there rather than forking (see [shared-module-usage.md](shared-module-usage.md)).

## Screens vs. components

### Rule

A **screen** is a routed destination registered with a navigator; it owns data fetching, navigation, and composition. A **component** is presentational and reused by screens. Screens live in `features/<feature>/screens/`; components in `features/<feature>/components/` (or `shared/components/` if cross-feature).

### Why

- Keeping the routed entrypoints separate from presentational pieces makes the feature's surface obvious and keeps components reusable across screens.

## `src/shared/` — cross-feature only

### Rule

`src/shared/` holds only building blocks used by **two or more features and owned by none**: shared primitive components (`Button`, `Text`, `Screen` wrapper, …), shared hooks (`useTheme`, `useSafeAreaInsets` wrappers, …), and shared utils. Feature-specific UI never lives here.

### Exceptions

- **Framework/platform directories** (`navigation/`, native config like `ios/`, `android/`, `assets/`) keep the structure the framework/tooling requires — they sit alongside `features/` and `shared/`.
- **Two different `shared/`s.** This `src/shared/` (cross-feature code *within* the mobile app) is distinct from the repository-level `shared/` module holding cross-**app** contracts (the DTOs the mobile app shares with the API). See the [root README](../../../../../README.md) and [shared/README.md](../../../shared/README.md).
