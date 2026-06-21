# API — PHP + Laravel

Conventions for the backend (`apps/api`) built with **PHP + Laravel**, organized as **one module per feature** with the standard controller → service → model (Eloquent) layering. The docs are **database-agnostic** in spirit; examples use **Eloquent**.

This is one backend stack; for the chooser and the alternatives, see the [api index](../README.md). For the repository-wide layout and the cross-app `shared/` module, see the [root README](../../../../README.md) and [shared/README.md](../../shared/README.md).

The docs are split into two buckets:

- **Architecture** — how the codebase is shaped: principles, patterns, and model/code/file conventions.
- **Testing** — how the test suite is designed and what it covers.

## Placeholders

Examples use **slots in angle brackets** that you replace with real names. The casing of the slot tells you the casing of the replacement.

| Slot | Replace with | Example replacement |
| --- | --- | --- |
| `<feature>` / `<Feature>` | a feature module vs. its class prefix | `payment` / `Payment` |
| `<model>` / `<Model>` | an Eloquent model (var/relation vs class) | `paymentMethod` / `PaymentMethod` |
| `<ModelA>` / `<ModelB>` | two distinct models in an interaction | `Order` / `Customer` |
| `<Enum>` / `<EnumValue>` | an enum and a case | `PaymentStatus` / `Succeeded` |
| `<name>` / `<NAME>` | a generic identifier (camel / SCREAMING) | `retryLimit` / `RETRY_LIMIT` |

**Fixed, non-slot names** are only: `ResponseBase` (the one shared type this blueprint defines — see [code-conventions.md](architecture/code-conventions.md#responsebase)) and Laravel/PHP framework names you don't own (`Controller`, `Model`, `FormRequest`, `JsonResource`, `ServiceProvider`, `config()`, …).

## Document structure

Convention docs follow a standard skeleton: a title + one-paragraph intro, then one `## <Topic>` section per rule, each with **`### Rule` → `### Why` → `### How to apply` → `### Exceptions`** (omit a part when it doesn't apply). Principle/overview docs are lists by nature and don't use this skeleton.

## Architecture

- [design-principles.md](architecture/design-principles.md) — SOLID and architectural principles for a Laravel layered codebase.
- [project-structure.md](architecture/project-structure.md) — Feature-first modules under `app/`, plus a `Shared/` namespace.
- [module-structure.md](architecture/module-structure.md) — Primary controller/service per feature; secondary ones in sub-namespaces.
- [module-model-ownership.md](architecture/module-model-ownership.md) — Every Eloquent model is owned by one feature's service; others go through that service.
- [data-access.md](architecture/data-access.md) — Eloquent through a feature's service; constructor injection from the container; query scopes over raw queries in callers.
- [database-models.md](architecture/database-models.md) — Eloquent models, foreign-key naming (`<relation>_id` column, `<relation>` relation, `<relation>Id` on the wire), API Resources, enum casts from a PHP enum.
- [strategy-pattern.md](architecture/strategy-pattern.md) — Strategy + Factory using the service container (tagged bindings) to replace enum-driven `match`/`if` chains.
- [public-access-pattern.md](architecture/public-access-pattern.md) — Sharing services between authenticated and public routes via an optional `userId` and an `isPublicAccess` flag.
- [code-conventions.md](architecture/code-conventions.md) — Service methods return a type implementing `ResponseBase`; constructor injection; bind interfaces in a `ServiceProvider`.
- [file-conventions.md](architecture/file-conventions.md) — One class per file (PSR-4); namespace-by-kind inside a feature; naming.
- [no-hardcoded-values.md](architecture/no-hardcoded-values.md) — Configurable values via `config()`/`.env` and config files; required model columns with no default for per-entity values.

## Testing

- [test-design.md](testing/test-design.md) — Feature-test-first: real app against a real database (`RefreshDatabase`), third-party boundaries faked (`Http::fake`, `Mail::fake`). One spec per endpoint; model factories and fixtures for setup.
