# Project structure (feature-first)

How the backend source tree is organized at the top level: **one self-contained package per feature** under `internal/features/`, a single `internal/shared/` for cross-cutting code, and a **composition root** in `cmd/api/main.go` that wires everything together. For how the layers are arranged inside one feature, see [module-structure.md](module-structure.md).

## Feature-first, not layer-first

### Rule

`internal/features/` is a **flat list of feature packages** — one folder per feature, each owning its handler, service, repository, model, and DTOs. There is **no top-level `handlers/`, `services/`, or `repositories/`** spanning features.

```
cmd/
  api/
    main.go                      # composition root: builds gin.Engine, wires deps, listens
internal/
  features/
    <feature>/
      handler.go                 # (*gin.Context) handlers          (see module-structure.md)
      service.go                 # business logic + model owner      (see module-model-ownership.md)
      repository.go              # data access for its model         (see data-access.md)
      model.go                   # entity/struct
      dto.go                     # request/response DTOs
      strategy/                  # strategy family, if the feature branches
  shared/                        # cross-cutting code owned by no single feature
    middleware/                  # auth, validation, error handler
    response_base.go             # the ResponseBase struct
    config.go                    # typed config loaded from env
```

### Why

- **Everything for a feature is in one package** — a change touches `internal/features/<feature>`, not three layer directories.
- **Deleting a feature is deleting a folder** plus removing its route registration and composition-root wiring.
- A contributor (or agent) finds a feature by name in one hop.

### How to apply

1. New feature → create `internal/features/<feature>/` with its handler, service, repository, and model.
2. Register its routes in `cmd/api/main.go` (a router group, e.g. `router.Group("/<feature>")`).
3. Construct its repository and service in `cmd/api/main.go` and pass the deps in (see [code-conventions.md](code-conventions.md)).
4. Anything a *second* feature needs moves to `internal/shared/`, never copied.

## The composition root

### Rule

Dependency wiring happens in **one place** — `cmd/api/main.go` — which constructs repositories and services with `New<X>...` constructors and registers their handlers on the `gin.Engine`. Feature code never constructs its own dependencies; it receives them.

### Why

- A single wiring point is the Go stand-in for a DI container: one place to see and swap every binding, and to substitute fakes in tests.

## `internal/shared/` — cross-cutting only

### Rule

`internal/shared/` holds only code used by **two or more features and owned by none**: the `ResponseBase` struct, global middleware (auth, validation, the error handler), config access, and common utilities. Feature-specific code never lives here.

### Exceptions

- **Two different `shared/`s.** This `internal/shared/` (cross-cutting code *within* the API app) is distinct from a shared contract package holding cross-**app** contracts (the API DTOs shared with the UI). See the [root README](../../../../../README.md) and [shared/README.md](../../../shared/README.md).
