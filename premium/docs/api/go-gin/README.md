# API — Go + Gin

Conventions for the backend (`apps/api`) built with **Go + Gin**, organized as **one package per feature** with a handler → service → repository layering. The docs are **database-agnostic** — they describe the shape of the code, not a specific driver or ORM.

Go has **no DI container** — dependencies are wired by hand in a **composition root** (`cmd/api/main.go`) — so the wiring rules are explicit `New<X>Service(repo)` constructors. The *principles* match the other stacks; the *idioms* are Go-native: packages (not classes), structs and interfaces, explicit `(T, error)` returns (no exceptions), `context.Context`, and Gin's `*gin.Context` handlers with a central error middleware. The Gin specifics are isolated to the handler layer, so the layering is **router-agnostic** — swapping Gin for another router touches only handlers.

This is one backend stack; for the chooser and the alternatives, see the [api index](../README.md). For the (optional) cross-app contract and repository layout, see the [root README](../../../../README.md) and [shared/README.md](../../shared/README.md).

The docs are split into two buckets:

- **Architecture** — how the codebase is shaped: principles, patterns, and model/code/file conventions.
- **Testing** — how the test suite is designed and what it covers.

## Placeholders

Examples use **slots in angle brackets** that you replace with real names. The casing of the slot tells you the casing of the replacement.

| Slot | Replace with | Example replacement |
| --- | --- | --- |
| `<feature>` / `<Feature>` | a feature package vs. its type prefix | `payment` / `Payment` |
| `<model>` / `<Model>` | a data model/entity (field vs type) | `paymentMethod` / `PaymentMethod` |
| `<ModelA>` / `<ModelB>` | two distinct models in an interaction | `Order` / `Customer` |
| `<Enum>` / `<EnumValue>` | an enum type and a member | `PaymentStatus` / `Succeeded` |
| `<name>` / `<NAME>` | a generic identifier (kebab file / SCREAMING const) | `retry-limit` / `RetryLimit` |

**Fixed, non-slot names** are only: `ResponseBase` (the one shared type this blueprint defines — see [code-conventions.md](architecture/code-conventions.md#responsebase)) and Gin/standard-library names you don't own (`gin.Engine`, `gin.RouterGroup`, `*gin.Context`, `context.Context`, the error-middleware signature).

## Document structure

Convention docs follow a standard skeleton: a title + one-paragraph intro, then one `## <Topic>` section per rule, each with **`### Rule` → `### Why` → `### How to apply` → `### Exceptions`** (omit a part when it doesn't apply). Principle/overview docs are lists by nature and don't use this skeleton.

## Architecture

- [design-principles.md](architecture/design-principles.md) — SOLID and architectural principles for a layered Go codebase.
- [project-structure.md](architecture/project-structure.md) — Feature-first source tree: one package per feature under `internal/features/`, plus `internal/shared/` and a composition root in `cmd/api/main.go`.
- [module-structure.md](architecture/module-structure.md) — Primary handler/service/repository per feature; secondary ones in sub-packages.
- [module-model-ownership.md](architecture/module-model-ownership.md) — Every model (and its repository) is owned by one feature's service; others go through that service.
- [data-access.md](architecture/data-access.md) — A repository per model behind an interface, injected via the constructor and wired in the composition root.
- [database-models.md](architecture/database-models.md) — Foreign-key naming (`<relation>` in code, `<relation>Id` on the wire), the serialization transform, enum fields from the typed-string enum.
- [strategy-pattern.md](architecture/strategy-pattern.md) — Strategy + Registry (a `map[<Enum>]Strategy`) replacing enum-driven `switch` chains.
- [public-access-pattern.md](architecture/public-access-pattern.md) — Sharing services between authenticated and public routes via an optional `userId` and an `isPublicAccess` flag.
- [code-conventions.md](architecture/code-conventions.md) — Service methods return a struct embedding `ResponseBase`; constructor injection wired in the composition root; thin handlers + centralized error middleware.
- [file-conventions.md](architecture/file-conventions.md) — One concern per `.go` file, package-by-feature, exported PascalCase identifiers; naming.
- [no-hardcoded-values.md](architecture/no-hardcoded-values.md) — Configurable values via a typed config struct loaded and validated from env; required model fields with no default for per-entity values.

## Testing

- [test-design.md](testing/test-design.md) — Integration-first: the real Gin router driven over HTTP (`httptest` + `testify`) against a real database (Testcontainers), third-party modules stubbed. One test file per endpoint; factories and fixtures for setup.
