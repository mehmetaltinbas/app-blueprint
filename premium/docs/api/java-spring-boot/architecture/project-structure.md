# Project structure (feature-first)

How the backend source tree is organized at the top level: **one package per feature**, plus a single `shared/` package for cross-cutting code. For how the layers are arranged inside one feature, see [module-structure.md](module-structure.md).

## Feature-first, not layer-first

### Rule

The base package is a **flat list of feature packages** — `com.<app>.<feature>` — each owning its controller, service, repository, entity, and DTOs. There is **no top-level layer split** (no `com.<app>.controllers`, `com.<app>.services`, `com.<app>.repositories` spanning features).

```
src/main/java/com/<app>/
  <feature-a>/
    <Feature>Controller.java       # primary @RestController   (see module-structure.md)
    <Feature>Service.java          # primary @Service + entity owner (see module-model-ownership.md)
    <Feature>Repository.java        # @Repository (Spring Data)  (see data-access.md)
    <Model>.java                    # @Entity
    dto/                            # request/response DTOs (records)
    strategy/                       # strategy beans, if the feature branches (see strategy-pattern.md)
    enums/  config/                 # feature-local enums, @ConfigurationProperties
  <feature-b>/
    ...
  shared/                           # cross-cutting beans owned by no single feature
  Application.java                  # @SpringBootApplication entrypoint
src/main/resources/
  application.yml                   # configuration (see no-hardcoded-values.md)
```

Spring component-scans the base package, so no manual registration is needed — a feature's beans are discovered by being in the scanned tree.

### Why

- **Everything for a feature is in one package** — a change touches `com.<app>.<feature>`, not four layer packages.
- **Deleting a feature is deleting a package.**
- **Package-private visibility** can keep a feature's internals (a repository, a mapper) hidden from other features, enforcing boundaries the compiler checks.
- A contributor (or agent) finds a feature by name in one hop.

### How to apply

1. New feature → create `com.<app>.<feature>` with its `@RestController`, `@Service`, `@Repository`, and `@Entity`.
2. No registration step — component scanning picks the beans up.
3. Add feature-local artifacts under sub-packages (`dto/`, `enums/`, `config/`) — see [file-conventions.md](file-conventions.md).
4. Anything a *second* feature needs moves to `shared/`, never copied.

## `shared/` — cross-cutting only

### Rule

The `shared/` package holds only code used by **two or more features and owned by none**: the `ResponseBase` type, global `@ControllerAdvice`/exception handling, filters/interceptors, base config, and common utilities. Feature-specific code never lives here.

### Exceptions

- **Two different `shared/`s.** This in-app `shared/` package (cross-cutting Java code) is distinct from the repository-level `shared/` module holding cross-**app** contracts (the API DTOs shared with the UI). See the [root README](../../../../../README.md) and [shared/README.md](../../../shared/README.md). For larger systems, promote features to Gradle/Maven modules with the same boundaries.
