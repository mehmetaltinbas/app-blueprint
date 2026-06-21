# Project structure (feature-first)

How the backend source tree is organized at the top level: **one self-contained module per feature**, plus a single `shared/` module for cross-cutting code. This doc covers the *whole-tree* layout; for how the controllers/services are arranged *inside* one module, see [module-structure.md](module-structure.md).

## Feature-first, not layer-first

### Rule

`src/` is a **flat list of feature modules** — one folder per feature (`src/<module>/`), each owning everything that feature needs: its module/controller/service, its data model, its DTOs, and its feature-local artifacts. There is **no layer-first split** — no top-level `controllers/`, `services/`, or `models/` directories that span features.

```
src/
  <module-a>/
    <module-a>.module.ts        # the NestJS module — wires the feature
    <module-a>.controller.ts    # primary controller   (see module-structure.md)
    <module-a>.service.ts       # primary service + model owner (see module-model-ownership.md)
    controllers/                # secondary controllers, if any
    services/                   # secondary services, if any
    strategies/                 # per-enum strategy families, if the feature branches (see strategy-pattern.md)
    types/                      # interfaces, request/response DTOs, type aliases
    enums/  constants/  utils/  # feature-local artifacts (see file-conventions.md)
    schemas/                    # the feature's data model definition
  <module-b>/
    ...
  shared/                       # cross-cutting code owned by no single feature (see below)
  app.module.ts                # imports every feature module
  main.ts                       # bootstrap
```

### Why

- **Everything for a change lives in one folder.** Adding or modifying a feature touches `src/<module>/`, not five sibling layer directories.
- **Deleting a feature is deleting a folder** — no dangling entries scattered across global `controllers/`/`services/`.
- **Directory-level Separation of Concerns.** The structure makes the module-per-feature principle physical (see [design-principles.md](design-principles.md) §8 and [module-model-ownership.md](module-model-ownership.md)).
- A contributor (or agent) locates a feature's code by name in one hop.

### How to apply

1. New feature → create `src/<module>/` with `<module>.module.ts`, `<module>.controller.ts`, `<module>.service.ts`.
2. Register the module in `src/app.module.ts`'s `imports`.
3. Add feature-local artifacts under the per-kind sub-folders ([file-conventions.md](file-conventions.md)); add secondary controllers/services per [module-structure.md](module-structure.md).
4. Anything a *second* feature needs moves down to `src/shared/`, never copied between features.

## `src/shared/` — cross-cutting only

### Rule

`src/shared/` holds only code used by **two or more features and owned by none**: the `ResponseBase` type, the `DB_MODELS_SYMBOL` data-access provider ([database-provider.md](database-provider.md)), global guards/interceptors/pipes/filters, config access, and common utilities. Feature-specific code never lives here.

### Why

- A single home for app-wide building blocks keeps features free of incidental coupling and prevents the same helper being re-implemented per feature (DRY).

### Exceptions

- **Two different `shared/`s.** This `src/shared/` (cross-cutting code *within* the API app) is distinct from the repository-level `shared/` module that holds cross-**app** contracts (the API request/response DTOs shared with the UI). See the [root README](../../../../../README.md) and [shared/README.md](../../../shared/README.md). Put inter-app contracts in the repo-level `shared/`; put intra-app plumbing in `src/shared/`.
