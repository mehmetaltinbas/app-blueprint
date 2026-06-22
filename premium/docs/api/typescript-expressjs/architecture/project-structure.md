# Project structure (feature-first)

How the backend source tree is organized at the top level: **one self-contained module per feature** under `src/features/`, a single `src/shared/` for cross-cutting code, and a **composition root** that wires everything together. For how the layers are arranged inside one feature, see [module-structure.md](module-structure.md).

## Feature-first, not layer-first

### Rule

`src/features/` is a **flat list of feature modules** — one folder per feature, each owning its router, controller, service, repository, model, and DTOs. There is **no top-level `controllers/`, `services/`, or `repositories/`** spanning features.

```
src/
  features/
    <feature>/
      <feature>.router.ts          # express.Router() for the feature
      <feature>.controller.ts      # (req,res,next) handlers      (see module-structure.md)
      <feature>.service.ts         # business logic + model owner (see module-model-ownership.md)
      <feature>.repository.ts       # data access for its model    (see data-access.md)
      <model>.model.ts             # entity/schema
      dto/  types/  enums/  constants/  utils/
      strategies/                  # strategy family, if the feature branches
  shared/                          # cross-cutting code owned by no single feature
    middleware/                    # auth, validation, error handler
    types/response-base.interface.ts
  app.ts                           # builds the Express app, mounts feature routers
  composition-root.ts              # constructs repositories + services, injects deps
  server.ts                        # bootstraps (listen)
```

### Why

- **Everything for a feature is in one folder** — a change touches `src/features/<feature>`, not three layer directories.
- **Deleting a feature is deleting a folder** plus removing its router mount and composition-root wiring.
- A contributor (or agent) finds a feature by name in one hop.

### How to apply

1. New feature → create `src/features/<feature>/` with its router, controller, service, repository, and model.
2. Mount its router in `app.ts` (`app.use('/<feature>', <feature>Router)`).
3. Construct its repository and service in `composition-root.ts` and pass the deps in (see [code-conventions.md](code-conventions.md)).
4. Anything a *second* feature needs moves to `src/shared/`, never copied.

## The composition root

### Rule

Dependency wiring happens in **one place** — `composition-root.ts` — which constructs repositories and services and injects them into the controllers/router factory. Feature code never constructs its own dependencies; it receives them.

### Why

- A single wiring point is the Express stand-in for a DI container: one place to see and swap every binding, and to substitute fakes in tests.

## `src/shared/` — cross-cutting only

### Rule

`src/shared/` holds only code used by **two or more features and owned by none**: the `ResponseBase` type, global middleware (auth, validation, the error handler), config access, and common utilities. Feature-specific code never lives here.

### Exceptions

- **Two different `shared/`s.** This `src/shared/` (cross-cutting code *within* the API app) is distinct from the repository-level `shared/` module holding cross-**app** contracts (the API DTOs shared with the UI). See the [root README](../../../../../README.md) and [shared/README.md](../../../shared/README.md).
