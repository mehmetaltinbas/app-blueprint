# Module structure: primary vs. secondary routers and services

How routers and services are laid out inside a feature package. The goal is a predictable place to find the entrypoint of a feature versus its supporting pieces. For the whole-tree layout, see [project-structure.md](project-structure.md).

## Rule

Every feature has **one primary router and one primary service** at the package root:

- `router.py` — the feature's `APIRouter`; thin path operations that validate and delegate.
- `service.py` — the owner of the feature's business logic and its model/repository (see [module-model-ownership.md](module-model-ownership.md)).

When a feature grows beyond that, **secondary** routers/services move into dedicated sub-modules:

- `routers/` — additional routers (e.g. a separate estimate group, or a public variant — see [public-access-pattern.md](public-access-pattern.md)).
- `services/` — additional services that split a distinct responsibility out of the primary service.

A secondary module is named for its specific role, not the feature: `<role>_service.py` (e.g. `<feature>_estimation_service.py`), never `<feature>_service_2.py`.

## Why

- The package root answers "where do I start reading this feature?" — the primary router and service.
- Splitting a focused concern into its own service keeps the primary service cohesive and independently testable.

## Exceptions

> A feature may keep a secondary router at the package root when it's the public counterpart of the primary one — e.g. `public_router.py` — instead of in a sub-module. See [public-access-pattern.md](public-access-pattern.md).
