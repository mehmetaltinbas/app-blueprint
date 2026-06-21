# Project structure (feature-first)

How the UI source tree is organized at the top level: **one self-contained folder per feature** under `src/features/`, plus a single `src/shared/` for app-wide building blocks. This doc covers the *whole-tree* layout; for how a feature's files are split by kind (components, hooks, utils…), see [file-conventions.md](file-conventions.md).

## Feature-first, not type-first

### Rule

`src/features/` is a **flat list of features** — one folder per feature, each owning everything that feature renders and needs: its components, hooks, state, utils, types. App-wide reusable building blocks live in `src/shared/`, mirroring the same per-kind sub-folders. There is **no global `components/` (or `hooks/`, `utils/`) dump** that spans features.

```
src/
  features/
    <feature-a>/
      components/             # this feature's components
      hooks/                  # this feature's hooks (composables/stores)
      utils/  constants/  enums/  types/   # feature-local artifacts (see file-conventions.md)
      state/                  # feature-local store slice, if any
    <feature-b>/
      ...
  shared/                     # cross-feature building blocks owned by no single feature
    components/  hooks/  utils/  constants/  enums/  types/
  app/  (or routes/)          # routing & page composition (framework-specific)
  store/                      # root state wiring, if a central store is used
  styles/  (or index.css)     # design-token definitions (see design-system/design-tokens.md)
```

### Why

- **Everything for a feature is in one place** — a change touches `src/features/<feature>/`, not three global directories.
- **Deleting a feature is deleting a folder.**
- **Directory-level Separation of Concerns**, making the module-per-feature principle physical (see [design-principles.md](design-principles.md) §8).
- A contributor (or agent) finds a feature's UI by name in one hop.

### How to apply

1. New feature → create `src/features/<feature>/` and add its components/hooks under the per-kind sub-folders ([file-conventions.md](file-conventions.md)).
2. Wire the feature into routing/composition under `app/` (or `routes/`).
3. Anything a *second* feature needs moves down to `src/shared/` — and if a shared artifact needs new behavior, revise it there rather than forking (see [shared-module-usage.md](shared-module-usage.md)).

## `src/shared/` — cross-feature only

### Rule

`src/shared/` holds only building blocks used by **two or more features and owned by none**: shared primitive components (`Button`, `Input`, `Dialog`, …), shared hooks (`useBreakpoint`, …), shared utils, and the entry point for design tokens. Feature-specific UI never lives here. How to consume these is governed by [shared-module-usage.md](shared-module-usage.md).

### Why

- One home for reusable UI keeps every feature consistent for free and prevents the same component being re-built per feature (DRY).

### Exceptions

- **Framework-dictated directories** (`app/` routing in Next.js, a `routes/` tree, `public/` assets) keep the structure the framework requires — they sit alongside `features/` and `shared/`, not inside them.
- **Two different `shared/`s.** This `src/shared/` (cross-feature code *within* the UI app) is distinct from the repository-level `shared/` module that holds cross-**app** contracts (the DTOs the UI shares with the API). See the [root README](../../../../README.md) and [shared/README.md](../../shared/README.md).
