# API — TypeScript + Express

Conventions for the backend (`apps/api`) built with **TypeScript + Express**, organized as **one module per feature** with a router → controller → service → repository layering. The docs are **database-agnostic** — they describe the shape of the code, not a specific ORM.

Express has **no DI container** — dependencies are wired by hand in a **composition root** — so the wiring rules differ from NestJS (see [code-conventions.md](architecture/code-conventions.md)). The *principles* match the other stacks; the *idioms* are Express-native: routers, `(req, res, next)` handlers, and centralized error middleware.

This is one backend stack; for the chooser and the alternatives, see the [api index](../README.md). For the repository-wide layout and the cross-app `shared/` module, see the [root README](../../../../README.md) and [shared/README.md](../../shared/README.md).

The docs are split into two buckets:

- **Architecture** — how the codebase is shaped: principles, patterns, and model/code/file conventions.
- **Testing** — how the test suite is designed and what it covers.

## Placeholders

Examples use **slots in angle brackets** that you replace with real names. The casing of the slot tells you the casing of the replacement.

| Slot | Replace with | Example replacement |
| --- | --- | --- |
| `<feature>` / `<Feature>` | a feature module vs. its class prefix | `payment` / `Payment` |
| `<model>` / `<Model>` | a data model/entity (field vs type) | `paymentMethod` / `PaymentMethod` |
| `<ModelA>` / `<ModelB>` | two distinct models in an interaction | `Order` / `Customer` |
| `<Enum>` / `<EnumValue>` | an enum and a member | `PaymentStatus` / `SUCCEEDED` |
| `<name>` / `<NAME>` | a generic identifier (kebab file / SCREAMING const) | `retry-limit` / `RETRY_LIMIT` |

**Fixed, non-slot names** are only: `ResponseBase` (the one shared type this blueprint defines — see [code-conventions.md](architecture/code-conventions.md#responsebase)) and Express/Node names you don't own (`Router`, `Request`, `Response`, `NextFunction`, the error-handling middleware signature).

## Document structure

Convention docs follow a standard skeleton: a title + one-paragraph intro, then one `## <Topic>` section per rule, each with **`### Rule` → `### Why` → `### How to apply` → `### Exceptions`** (omit a part when it doesn't apply). Principle/overview docs are lists by nature and don't use this skeleton.

## Architecture

- [design-principles.md](architecture/design-principles.md) — SOLID and architectural principles for a layered Express codebase.
- [project-structure.md](architecture/project-structure.md) — Feature-first source tree: one module per feature under `src/features/`, plus `src/shared/` and a composition root.
- [module-structure.md](architecture/module-structure.md) — Primary router/controller/service per feature; secondary ones in sub-folders.
- [module-model-ownership.md](architecture/module-model-ownership.md) — Every model (and its repository) is owned by one feature's service; others go through that service.
- [data-access.md](architecture/data-access.md) — A repository per model behind an interface, injected via the constructor and wired in the composition root.
- [database-models.md](architecture/database-models.md) — Foreign-key naming (`<relation>` in code, `<relation>Id` on the wire), the serialization transform, enum fields from the TypeScript enum.
- [strategy-pattern.md](architecture/strategy-pattern.md) — Strategy + Factory + Registry (a barrel array → a `Map`) replacing enum-driven `switch` chains.
- [public-access-pattern.md](architecture/public-access-pattern.md) — Sharing services between authenticated and public routes via an optional `userId` and an `isPublicAccess` flag.
- [code-conventions.md](architecture/code-conventions.md) — Service methods return a type extending `ResponseBase`; constructor injection wired in the composition root; absolute imports; thin controllers + centralized error middleware.
- [file-conventions.md](architecture/file-conventions.md) — One export per file, dedicated directories per kind, no barrels (except the strategy registry); naming.
- [no-hardcoded-values.md](architecture/no-hardcoded-values.md) — Configurable values via a typed config module sourced from env; required model fields with no default for per-entity values.

## Testing

- [test-design.md](testing/test-design.md) — Integration-first: the real Express app driven over HTTP (`supertest`) against a real database, third-party modules stubbed. One spec per endpoint; factories and fixtures for setup.
