# Project structure (feature-first)

How the backend source tree is organized at the top level: **one folder per feature**, plus a single `Shared/` folder for cross-cutting code. For how the layers are arranged inside one feature, see [module-structure.md](module-structure.md).

## Feature-first, not layer-first

### Rule

The project root is a **flat list of feature folders** under `Features/` — `Features/<Feature>/` — each owning its controller, service, repository, entity, and DTOs. There is **no top-level layer split** (no global `Controllers/`, `Services/`, `Models/` folders spanning features).

```
src/<App>.Api/
  Features/
    <Feature-a>/
      <Feature>Controller.cs        # primary [ApiController]      (see module-structure.md)
      <Feature>Service.cs           # primary service + entity owner (see module-model-ownership.md)
      I<Feature>Service.cs          # the service interface
      <Feature>Repository.cs        # repository impl (EF Core)     (see data-access.md)
      I<Feature>Repository.cs       # the repository interface
      <Model>.cs                    # EF Core entity
      Dtos/                         # request/response DTOs (records)
      Strategies/                   # strategy types, if the feature branches (see strategy-pattern.md)
      Enums/  Settings/             # feature-local enums, options classes
    <Feature-b>/
      ...
  Shared/                           # cross-cutting code owned by no single feature
  Program.cs                        # app entrypoint + DI registrations
appsettings.json                    # configuration (see no-hardcoded-values.md)
```

Registrations live in `Program.cs` (or per-feature extension methods called from it); there is no convention-based auto-scan, so wiring a feature is an explicit `builder.Services.AddScoped<I<Feature>Service, <Feature>Service>()`.

### Why

- **Everything for a feature is in one folder** — a change touches `Features/<Feature>/`, not four layer folders.
- **Deleting a feature is deleting a folder** (plus removing its registrations).
- **Namespace-by-feature** keeps a feature's types grouped, so a contributor (or agent) finds a feature by name in one hop.

### How to apply

1. New feature → create `Features/<Feature>/` with its controller, `I<Feature>Service`/`<Feature>Service`, `I<Feature>Repository`/`<Feature>Repository`, and entity.
2. Register the service and repository in `Program.cs`: `builder.Services.AddScoped<I<Feature>Service, <Feature>Service>()`.
3. Add feature-local artifacts under sub-folders (`Dtos/`, `Enums/`, `Settings/`) — see [file-conventions.md](file-conventions.md).
4. Anything a *second* feature needs moves to `Shared/`, never copied.

## `Shared/` — cross-cutting only

### Rule

The `Shared/` folder holds only code used by **two or more features and owned by none**: the `IResponseBase` type, global exception-handling middleware, filters, base configuration, and common helpers. Feature-specific code never lives here.

### Exceptions

- **Two different `Shared/`s.** This in-app `Shared/` folder (cross-cutting C# code) is distinct from a shared contract package holding cross-**app** contracts (the API DTOs shared with the UI). See the [root README](../../../../../README.md) and [shared/README.md](../../../shared/README.md). For larger systems, promote features to separate class-library projects with the same boundaries.
