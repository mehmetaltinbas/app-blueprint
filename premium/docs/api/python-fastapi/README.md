# API — Python + FastAPI

Conventions for the backend (`apps/api`) built with **Python + FastAPI**, organized as **one package per feature** with a router → service → repository layering. **Pydantic** models the I/O; **`Depends`** wires dependencies. The docs are **database-agnostic** in spirit; examples use SQLAlchemy.

This is one backend stack; for the chooser and the alternatives, see the [api index](../README.md). For the (optional) cross-app contract and repository layout, see the [root README](../../../../README.md) and [shared/README.md](../../shared/README.md).

The docs are split into two buckets:

- **Architecture** — how the codebase is shaped: principles, patterns, and model/code/file conventions.
- **Testing** — how the test suite is designed and what it covers.

## Placeholders

Examples use **slots in angle brackets** that you replace with real names. The casing of the slot tells you the casing of the replacement.

| Slot | Replace with | Example replacement |
| --- | --- | --- |
| `<feature>` / `<Feature>` | a feature package vs. its class prefix | `payment` / `Payment` |
| `<model>` / `<Model>` | an entity (field/var vs class) | `payment_method` / `PaymentMethod` |
| `<ModelA>` / `<ModelB>` | two distinct entities in an interaction | `Order` / `Customer` |
| `<Enum>` / `<EnumValue>` | an enum and a member | `PaymentStatus` / `SUCCEEDED` |
| `<name>` / `<NAME>` | a generic identifier (snake / SCREAMING) | `retry_limit` / `RETRY_LIMIT` |

**Fixed, non-slot names** are only: `ResponseBase` (the one shared type this blueprint defines — see [code-conventions.md](architecture/code-conventions.md#responsebase)) and FastAPI/Pydantic names you don't own (`APIRouter`, `Depends`, `BaseModel`, `response_model`).

## Document structure

Convention docs follow a standard skeleton: a title + one-paragraph intro, then one `## <Topic>` section per rule, each with **`### Rule` → `### Why` → `### How to apply` → `### Exceptions`** (omit a part when it doesn't apply). Principle/overview docs are lists by nature and don't use this skeleton.

## Architecture

- [design-principles.md](architecture/design-principles.md) — SOLID and architectural principles for a FastAPI layered codebase.
- [project-structure.md](architecture/project-structure.md) — Feature-first packages, plus a `shared/` package and `main.py`.
- [module-structure.md](architecture/module-structure.md) — Primary router/service per feature; secondary ones in sub-modules.
- [module-model-ownership.md](architecture/module-model-ownership.md) — Every model (and its repository) is owned by one feature's service; others go through that service.
- [data-access.md](architecture/data-access.md) — A repository per model, the session via `Depends`, and how a service reaches only its own repository.
- [database-models.md](architecture/database-models.md) — Models, foreign-key naming (`<relation>_id` column, `<relation>` relationship, `<relation>Id` on the wire), Pydantic schemas, enum columns from a Python enum.
- [strategy-pattern.md](architecture/strategy-pattern.md) — Strategy + Factory using a registry dict, replacing enum-driven `match`/`if` chains.
- [public-access-pattern.md](architecture/public-access-pattern.md) — Sharing services between authenticated and public routes via an optional `user_id` and an `is_public_access` flag.
- [code-conventions.md](architecture/code-conventions.md) — Service methods return a type extending `ResponseBase`; `Depends`-wired dependencies; `response_model` on path operations.
- [file-conventions.md](architecture/file-conventions.md) — One artifact per module, package-by-kind inside a feature, `snake_case`, minimal `__init__.py`.
- [no-hardcoded-values.md](architecture/no-hardcoded-values.md) — Configurable values via a Pydantic `Settings` object from env; required model columns with no default for per-entity values.

## Testing

- [test-design.md](testing/test-design.md) — Layered: unit for pure logic, integration via `TestClient` against a real database, and a thin contract layer. Use whichever fit.
