# C# + ASP.NET Core

Conventions for a **C# + ASP.NET Core** backend organized as **one folder per feature**, with the standard `[ApiController]` → service → repository layering. Examples use EF Core.

## Placeholders

| Slot | Replace with | Example |
| --- | --- | --- |
| `<feature>` / `<Feature>` | a feature folder vs. type prefix | `payment` / `Payment` |
| `<model>` / `<Model>` | an entity (field/var vs class) | `paymentMethod` / `PaymentMethod` |
| `<Enum>` / `<EnumValue>` | an enum and a member | `PaymentStatus` / `Succeeded` |
| `<name>` / `<NAME>` | a generic identifier (camel / SCREAMING) | `retryLimit` / `RETRY_LIMIT` |

Fixed names: `ResponseBase`/`IResponseBase` and ASP.NET Core / EF Core framework names (`[ApiController]`, `[HttpPost]`, `ControllerBase`, `DbContext`, `IOptions<T>`, `IServiceCollection`).

## Document structure

Convention docs follow **`### Rule` → `### Why` → `### How to apply` → `### Exceptions`** per topic. Principle lists are exempt.

## Contents

- [design-principles.md](design-principles.md) — SOLID + architectural principles for an ASP.NET Core layered codebase.
- [file-conventions.md](file-conventions.md) — one public type per file, namespace-by-feature, folder-by-kind inside a feature, naming.
- [code-conventions.md](code-conventions.md) — the `IResponseBase` envelope, constructor injection against interfaces, `Program.cs` registrations.
- [test-design.md](test-design.md) — how the test suite is structured; pick the layers that fit (unit / integration / contract).
