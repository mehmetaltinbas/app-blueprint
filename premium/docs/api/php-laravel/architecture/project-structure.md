# Project structure (feature-first)

How the backend source tree is organized at the top level: **one module per feature**, plus a single `Shared/` namespace for cross-cutting code. For how the layers are arranged inside one feature, see [module-structure.md](module-structure.md).

## Feature-first, not type-first

### Rule

Organize **by feature**, not by Laravel type. Laravel's default scaffolding is type-first (`app/Http/Controllers`, `app/Models`, `app/Services`); instead, give each feature its own namespace under `app/` owning its controller, service, model, requests, resources, and DTOs. There is **no top-level `Controllers/` or `Models/` directory spanning features**.

```
app/
  Features/
    <Feature>/
      <Feature>Controller.php        # primary controller        (see module-structure.md)
      <Feature>Service.php           # primary service + model owner (see module-model-ownership.md)
      <Model>.php                    # Eloquent model            (see data-access.md)
      Requests/<Action>Request.php   # Form Request validation
      Resources/<Model>Resource.php  # API Resource (wire shape)
      Dto/                           # request/result DTOs
      Strategies/                    # strategy classes, if the feature branches
      Enums/                         # feature-local enums
  Shared/                           # cross-cutting code owned by no single feature
  Providers/<App>ServiceProvider.php # container bindings (see code-conventions.md)
routes/api.php                       # routes → feature controllers
config/                              # configuration (see no-hardcoded-values.md)
database/migrations/  database/factories/
```

PSR-4 autoloading maps `App\Features\<Feature>\…` to these paths; routes in `routes/api.php` point at the feature controllers.

### Why

- **Everything for a feature is in one namespace** — a change touches `app/Features/<Feature>`, not four type directories.
- **Deleting a feature is deleting a directory.**
- A contributor (or agent) finds a feature by name in one hop.

### How to apply

1. New feature → create `app/Features/<Feature>/` with its controller, service, model, requests, and resources.
2. Register its routes in `routes/api.php` (grouped/prefixed by feature).
3. Add migrations under `database/migrations/` and factories under `database/factories/`.
4. Anything a *second* feature needs moves to `App\Shared`, never copied.

## `Shared/` — cross-cutting only

### Rule

The `Shared/` namespace holds only code used by **two or more features and owned by none**: the `ResponseBase` type, base classes, global middleware, exception handling, and common utilities. Feature-specific code never lives here.

### Exceptions

- **Two different shared scopes.** This in-app `App\Shared` (cross-cutting PHP) is distinct from the repository-level `shared/` module holding cross-**app** contracts (the API DTOs shared with the UI). See the [root README](../../../../../README.md) and [shared/README.md](../../../shared/README.md). For larger systems, promote features to packages with the same boundaries.
