# Module structure: primary vs. secondary handlers, services

How handlers, services, and repositories are laid out inside a feature package. The goal is a predictable place to find the entrypoint of a feature versus its supporting pieces. For the whole-tree layout, see [project-structure.md](project-structure.md).

## Rule

Every feature has **one primary handler, service, and repository** at the package root:

- `handler.go` — the feature's `*gin.Context` handlers, mapping paths to service calls; registers its routes on a `*gin.RouterGroup`.
- `service.go` — the owner of the feature's business logic and its model/repository (see [module-model-ownership.md](module-model-ownership.md)).
- `repository.go` — data access for the feature's model (see [data-access.md](data-access.md)).

When a feature grows beyond that, the **secondary** handlers/services move into dedicated sub-packages:

- `handler/` — additional handlers (e.g. a separate estimate group, or a public variant — see [public-access-pattern.md](public-access-pattern.md)).
- `service/` — additional services that split a distinct responsibility out of the primary service (estimation, guarding, monitoring, etc.).

A secondary file is named for its specific role, not the feature: `<role>_service.go` (e.g. `estimation_service.go`), never `service2.go`.

## Why

- The package root answers "where do I start reading this feature?" in one glance — the handler, service, and repository.
- Splitting a focused concern into its own service keeps the primary service cohesive and each piece independently testable.
- Grouping the extras under sub-packages keeps the root uncluttered as a feature accumulates surface area.

## Exceptions

> A feature may keep a secondary handler at the package root when it's the public counterpart of the primary one — e.g. `public_handler.go` — instead of in a sub-package. See [public-access-pattern.md](public-access-pattern.md).
