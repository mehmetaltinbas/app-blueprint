# Module structure: primary vs. secondary services and controllers

How services and controllers are laid out inside a feature module. The goal is a predictable place to find the entrypoint of a module versus its supporting pieces. For the whole-tree feature-first layout (one module per feature), see [project-structure.md](project-structure.md).

## Rule

Every module has **one primary controller and one primary service** at the module root:

- `<module>.controller.ts` — the main HTTP surface for the feature.
- `<module>.service.ts` — the owner of the module's domain logic and its data model (see [module-model-ownership.md](module-model-ownership.md)).

When a module grows beyond that, the **secondary** controllers/services are grouped into dedicated subfolders:

- `controllers/` — additional controllers (e.g. a separate estimate endpoint group, or a public/unauthenticated variant).
- `services/` — additional services that split a distinct responsibility out of the primary service (estimation, guarding, counting, monitoring, etc.).

A secondary file is named for its specific role, not the module: `<role>.service.ts` (e.g. `<module>-estimation.service.ts`), never `<module>-2.service.ts`.

## Why

- The module root answers "where do I start reading this feature?" in one glance — the primary controller and service.
- Splitting a focused concern (cost estimation, guarding, token counting) into its own service keeps the primary service cohesive and each piece independently testable.
- Grouping the extras under `services/` and `controllers/` keeps the root uncluttered as a module accumulates surface area.

## Exceptions

> Note on placement consistency: a few modules keep a secondary controller/service at the module root when it is the public counterpart of an endpoint in the primary controller/service — e.g. `<module>/public-<module>.controller.ts` — instead of in a subfolder. See [public-access-pattern.md](public-access-pattern.md).
