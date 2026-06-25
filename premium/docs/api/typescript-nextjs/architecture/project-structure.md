# Project structure (feature-first)

How the source tree is organized: **routing files under `app/`** (thin, framework-dictated), **all logic under `src/features/`** (one module per feature), and a single `src/shared/`. For how a feature's layers are arranged, see [module-structure.md](module-structure.md).

## Routing files live under `app/`, thin

### Rule

`app/` holds only the framework's special files — `route.ts` (API handlers), `page.tsx`, `layout.tsx`, server actions. These stay **thin**: parse input, call a service, return a response. No business logic, no data access inline.

```
app/
  api/<route>/route.ts      # handler → delegates to src/features/<feature>
  <feature>/page.tsx        # page → renders components, calls services/actions
```

## Logic is feature-first under `src/features/`

### Rule

`src/features/` is a flat list of features, each owning its service, repository, model, DTOs, and feature-local artifacts. No global `services/` or `repositories/` spanning features.

```
src/
  features/<feature>/
    <feature>.service.ts         # service functions (business logic + model owner)
    <feature>.repository.ts       # data access for its model (see data-access.md)
    <model>.model.ts             # entity/schema
    dto/  types/  enums/  constants/  utils/
    strategies/                  # strategy family, if the feature branches
  shared/                        # cross-cutting code owned by no single feature
    db.ts                        # the single DB client instance
    config.ts                    # typed config (see no-hardcoded-values.md)
    types/response-base.interface.ts
```

### Why

- Everything for a feature is in one folder; deleting a feature is deleting a folder plus its `app/` route.
- Keeping `app/` thin means the testable logic lives in plain functions, not framework-bound files.

### How to apply

1. New feature → `src/features/<feature>/` with its service, repository, model.
2. Add the route under `app/api/<route>/route.ts`, delegating to the service.
3. Anything a second feature needs moves to `src/shared/`.

## `src/shared/` — cross-cutting only

### Rule

`src/shared/` holds only code used by **two or more features and owned by none**: the `ResponseBase` type, the single DB client instance, config, shared middleware/utilities. Feature-specific code never lives here.

### Exceptions

- `app/`'s framework files keep the names Next.js requires.
- **Two different `shared/`s.** This `src/shared/` (cross-cutting code within the API app) is distinct from a shared contract package holding cross-**app** contracts (the API DTOs shared with the UI). See the [root README](../../../../../README.md) and [shared/README.md](../../../shared/README.md).
