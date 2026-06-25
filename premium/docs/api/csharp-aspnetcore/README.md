# API — C# + ASP.NET Core

Conventions for the backend (`apps/api`) built with **C# + ASP.NET Core**, organized as **one folder per feature** with the standard `[ApiController]` → service → repository layering. The docs are **database-agnostic** in spirit; examples use **EF Core**.

This is one backend stack; for the chooser and the alternatives, see the [api index](../README.md). For the (optional) cross-app contract and repository layout, see the [root README](../../../../README.md) and [shared/README.md](../../shared/README.md).

The docs are split into two buckets:

- **Architecture** — how the codebase is shaped: principles, patterns, and model/code/file conventions.
- **Testing** — how the test suite is designed and what it covers.

## Placeholders

Examples use **slots in angle brackets** that you replace with real names. The casing of the slot tells you the casing of the replacement.

| Slot | Replace with | Example replacement |
| --- | --- | --- |
| `<feature>` / `<Feature>` | a feature folder vs. its type prefix | `payment` / `Payment` |
| `<model>` / `<Model>` | an entity (field/var vs class) | `paymentMethod` / `PaymentMethod` |
| `<ModelA>` / `<ModelB>` | two distinct entities in an interaction | `Order` / `Customer` |
| `<Enum>` / `<EnumValue>` | an enum and a member | `PaymentStatus` / `Succeeded` |
| `<name>` / `<NAME>` | a generic identifier (camel / SCREAMING) | `retryLimit` / `RETRY_LIMIT` |

**Fixed, non-slot names** are only: `ResponseBase`/`IResponseBase` (the one shared type this blueprint defines — see [code-conventions.md](architecture/code-conventions.md#responsebase)) and ASP.NET Core / EF Core framework names you don't own (`[ApiController]`, `[HttpPost]`, `ControllerBase`, `DbContext`, `IOptions<T>`, `IServiceCollection`, …).

## Document structure

Convention docs follow a standard skeleton: a title + one-paragraph intro, then one `## <Topic>` section per rule, each with **`### Rule` → `### Why` → `### How to apply` → `### Exceptions`** (omit a part when it doesn't apply). Principle/overview docs are lists by nature and don't use this skeleton.

## Architecture

- [design-principles.md](architecture/design-principles.md) — SOLID and architectural principles for an ASP.NET Core layered codebase.
- [project-structure.md](architecture/project-structure.md) — Feature-first folders: one folder per feature, plus a `Shared/` folder.
- [module-structure.md](architecture/module-structure.md) — Primary controller/service per feature; secondary ones in sub-folders.
- [module-model-ownership.md](architecture/module-model-ownership.md) — Every entity (and its repository) is owned by one feature's service; others go through that service.
- [data-access.md](architecture/data-access.md) — EF Core repositories behind interfaces, constructor injection, and how a service reaches only its own repository.
- [database-models.md](architecture/database-models.md) — EF Core entities, foreign-key naming (nav property vs `<relation>Id` on the wire), DTO mapping, enum columns from the C# enum.
- [strategy-pattern.md](architecture/strategy-pattern.md) — Strategy + Factory using DI collection injection (`IEnumerable<IXStrategy>`), replacing enum-driven `switch` chains.
- [public-access-pattern.md](architecture/public-access-pattern.md) — Sharing services between authenticated and public endpoints via an optional `userId` and an `isPublicAccess` flag.
- [code-conventions.md](architecture/code-conventions.md) — Service methods return a type implementing `IResponseBase`; constructor injection against interfaces; registrations in `Program.cs`, never new-ing collaborators.
- [file-conventions.md](architecture/file-conventions.md) — One public type per `.cs` file (matching the filename); namespace-by-feature; naming.
- [no-hardcoded-values.md](architecture/no-hardcoded-values.md) — Configurable values via the Options pattern (`IOptions<XSettings>`) bound from `appsettings`/env; required entity fields with no default for per-entity values.

## Testing

- [test-design.md](testing/test-design.md) — Integration-first: the real app via `WebApplicationFactory<Program>` over HTTP against a real database (Testcontainers), third-party services faked via test registrations. One spec per endpoint; factories and fixtures for setup.
