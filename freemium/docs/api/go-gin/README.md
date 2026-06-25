# Go + Gin

Conventions for a backend built on **Go + Gin**, organized as **one package per feature** with handler → service → repository layering. The docs are **database-agnostic**.

Go has **no DI container** — dependencies are wired by hand in a **composition root** (`cmd/api/main.go`) with `New<X>Service(repo)` constructors. The *principles* are the same as the other stacks; the *idioms* are Go-native: packages, structs and interfaces, explicit `(T, error)` returns, `context.Context`, and Gin's `*gin.Context` handlers. The Gin specifics stay in the handler layer, so the layering is router-agnostic.

## Placeholders

| Slot | Replace with | Example |
| --- | --- | --- |
| `<feature>` / `<Feature>` | a feature package vs. type prefix | `payment` / `Payment` |
| `<model>` / `<Model>` | a data model/entity (field vs type) | `paymentMethod` / `PaymentMethod` |
| `<Enum>` / `<EnumValue>` | an enum type and a member | `PaymentStatus` / `Succeeded` |
| `<name>` / `<NAME>` | a generic identifier (kebab / SCREAMING) | `retry-limit` / `RetryLimit` |

Fixed names: `ResponseBase` and Gin/standard-library names (`gin.Engine`, `*gin.Context`, `context.Context`).

## Document structure

Convention docs follow **`### Rule` → `### Why` → `### How to apply` → `### Exceptions`** per topic. Principle lists are exempt.

## Contents

- [design-principles.md](design-principles.md) — SOLID + architectural principles for a layered Go codebase.
- [file-conventions.md](file-conventions.md) — one concern per `.go` file, package-by-feature, naming.
- [code-conventions.md](code-conventions.md) — the `ResponseBase` envelope, thin handlers + error middleware, composition-root injection.
- [test-design.md](test-design.md) — how the test suite is structured; pick the layers that fit (unit / integration / contract).
