# Module structure: primary vs. secondary routers, controllers, services

How routers, controllers, and services are laid out inside a feature module. The goal is a predictable place to find the entrypoint of a feature versus its supporting pieces. For the whole-tree layout, see [project-structure.md](project-structure.md).

## Rule

Every feature has **one primary router, controller, and service** at the module root:

- `<feature>.router.ts` — the feature's `express.Router()`, mapping paths to controller handlers.
- `<feature>.controller.ts` — the `(req, res, next)` handlers; thin, delegating to the service.
- `<feature>.service.ts` — the owner of the feature's business logic and its model/repository (see [module-model-ownership.md](module-model-ownership.md)).

When a feature grows beyond that, the **secondary** controllers/services move into dedicated sub-folders:

- `controllers/` — additional handlers (e.g. a separate estimate group, or a public variant — see [public-access-pattern.md](public-access-pattern.md)).
- `services/` — additional services that split a distinct responsibility out of the primary service (estimation, guarding, monitoring, etc.).

A secondary file is named for its specific role, not the feature: `<role>.service.ts` (e.g. `<feature>-estimation.service.ts`), never `<feature>-2.service.ts`.

## Why

- The module root answers "where do I start reading this feature?" in one glance — the router, controller, and service.
- Splitting a focused concern into its own service keeps the primary service cohesive and each piece independently testable.
- Grouping the extras under sub-folders keeps the root uncluttered as a feature accumulates surface area.

## Exceptions

> A feature may keep a secondary controller/router at the module root when it's the public counterpart of the primary one — e.g. `public-<feature>.controller.ts` — instead of in a sub-folder. See [public-access-pattern.md](public-access-pattern.md).
