# Module structure: primary vs. secondary controllers and services

How controllers and services are laid out inside a feature folder. The goal is a predictable place to find the entrypoint of a feature versus its supporting pieces. For the whole-tree layout, see [project-structure.md](project-structure.md).

## Rule

Every feature has **one primary controller and one primary service** at the folder root:

- `<Feature>Controller.cs` — the main `[ApiController]` for the feature.
- `<Feature>Service.cs` (behind `I<Feature>Service`) — the owner of the feature's business logic and its entity/repository (see [module-model-ownership.md](module-model-ownership.md)).

When a feature grows beyond that, **secondary** controllers/services move into dedicated sub-folders:

- `Controllers/` — additional `[ApiController]`s (e.g. a separate estimate endpoint group, or a public variant — see [public-access-pattern.md](public-access-pattern.md)).
- `Services/` — additional services (behind their own interfaces) that split a distinct responsibility out of the primary service (estimation, guarding, monitoring, etc.).

A secondary class is named for its specific role, not the feature: `<Role>Service` (e.g. `<Feature>EstimationService`), never `<Feature>Service2`.

## Why

- The folder root answers "where do I start reading this feature?" in one glance — the primary controller and service.
- Splitting a focused concern into its own service keeps the primary service cohesive and each piece independently testable.
- Grouping the extras under sub-folders keeps the root uncluttered as a feature accumulates surface area.

## Exceptions

> A feature may keep a secondary controller at the folder root when it's the public counterpart of the primary controller — e.g. `Public<Feature>Controller` — instead of in a sub-folder. See [public-access-pattern.md](public-access-pattern.md).
