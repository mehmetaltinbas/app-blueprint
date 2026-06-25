# Project structure (feature-first)

How the source tree is organized: **one package per feature**, plus a single `shared/` package and `main.py`. For how the layers are arranged inside one feature, see [module-structure.md](module-structure.md).

## Feature-first, not layer-first

### Rule

The app package is a flat list of feature packages — `app/<feature>/` — each owning its router, service, repository, model, and schemas. There is **no top-level `routers/`, `services/`, or `models/`** spanning features.

```
app/
  <feature>/
    router.py             # APIRouter for the feature      (see module-structure.md)
    service.py            # business logic + model owner    (see module-model-ownership.md)
    repository.py         # data access for its model       (see data-access.md)
    models.py             # ORM model(s)
    schemas/              # Pydantic request/response models
    strategies/           # strategy classes, if the feature branches
    enums.py
  shared/                 # cross-cutting code owned by no single feature
    response_base.py      # the ResponseBase model
    database.py           # engine + session factory
    config.py             # Settings (see no-hardcoded-values.md)
    dependencies.py       # shared Depends providers
  main.py                 # builds FastAPI(), includes each feature's router
```

### Why

- Everything for a feature is in one package; deleting a feature is deleting a package plus its `include_router` line.
- A contributor (or agent) finds a feature by name in one hop.

### How to apply

1. New feature → `app/<feature>/` with `router.py`, `service.py`, `repository.py`, `models.py`, `schemas/`.
2. `app.include_router(<feature>.router)` in `main.py`.
3. Anything a second feature needs moves to `app/shared/`.

## `shared/` — cross-cutting only

### Rule

`app/shared/` holds only code used by **two or more features and owned by none**: `ResponseBase`, the DB engine/session factory, `Settings`, shared dependencies, and common utilities. Feature-specific code never lives here.

### Exceptions

- **Two different shared scopes.** This in-app `app/shared/` (cross-cutting Python) is distinct from a shared contract package holding cross-**app** contracts (the API schemas shared with clients — e.g. an OpenAPI spec). See the [root README](../../../../../README.md) and [shared/README.md](../../../shared/README.md).
