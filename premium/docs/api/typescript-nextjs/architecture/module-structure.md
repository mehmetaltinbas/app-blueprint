# Module structure: primary vs. secondary services

How handlers and services are laid out inside a feature module. The goal is a predictable place to find the entrypoint of a feature versus its supporting pieces. For the whole-tree layout, see [project-structure.md](project-structure.md).

## Rule

Every feature has **one primary service** at the module root, and its routes live under `app/`:

- `app/api/<feature>/.../route.ts` — the feature's route handlers; thin, delegating to the service.
- `src/features/<feature>/<feature>.service.ts` — the owner of the feature's business logic and its model/repository (see [module-model-ownership.md](module-model-ownership.md)).

When a feature grows beyond that, **secondary** services move into a dedicated sub-folder:

- `services/` — additional service modules that split a distinct responsibility out of the primary service (estimation, guarding, monitoring, etc.).

A secondary file is named for its specific role, not the feature: `<role>.service.ts` (e.g. `<feature>-estimation.service.ts`), never `<feature>-2.service.ts`.

## Why

- The module root answers "where do I start reading this feature?" — the primary service; the route graph is visible under `app/`.
- Splitting a focused concern into its own service module keeps the primary service cohesive and each piece independently testable.

## Exceptions

> A feature may expose a **public** route group (a separate folder under `app/api/public/<feature>/`) that calls the same service with the public-access flags — see [public-access-pattern.md](public-access-pattern.md).
