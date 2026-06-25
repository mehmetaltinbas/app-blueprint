# TypeScript + Express

Conventions for a backend built on **TypeScript + Express**, organized as **one module per feature** with router → controller → service → repository layering. The docs are **database-agnostic**.

Express has **no DI container** — dependencies are wired by hand in a **composition root** — so the wiring differs from NestJS (see [code-conventions.md](code-conventions.md)). The *principles* are the same; the *idioms* are Express-native.

## Placeholders

| Slot | Replace with | Example |
| --- | --- | --- |
| `<feature>` / `<Feature>` | a feature module vs. class prefix | `payment` / `Payment` |
| `<model>` / `<Model>` | a data model/entity (field vs type) | `paymentMethod` / `PaymentMethod` |
| `<Enum>` / `<EnumValue>` | an enum and a member | `PaymentStatus` / `SUCCEEDED` |
| `<name>` / `<NAME>` | a generic identifier (kebab / SCREAMING) | `retry-limit` / `RETRY_LIMIT` |

Fixed names: `ResponseBase` and Express/Node names (`Router`, `Request`, `Response`, `NextFunction`).

## Document structure

Convention docs follow **`### Rule` → `### Why` → `### How to apply` → `### Exceptions`** per topic. Principle lists are exempt.

## Contents

- [design-principles.md](design-principles.md) — SOLID + architectural principles for a layered Express codebase.
- [file-conventions.md](file-conventions.md) — one export per file, dedicated directories per kind, naming.
- [code-conventions.md](code-conventions.md) — the `ResponseBase` envelope, thin controllers + error middleware, composition-root injection.
- [test-design.md](test-design.md) — how the test suite is structured; pick the layers that fit (unit / integration / contract).
