# TypeScript + NestJS

Conventions for a **TypeScript + NestJS** backend organized as **one module per feature**. The docs are **database-agnostic** — they describe the shape of the code, not a specific ORM/ODM.

## Placeholders

Slots in angle brackets are replaced with your real names; casing of the slot signals casing of the replacement.

| Slot | Replace with | Example |
| --- | --- | --- |
| `<module>` / `<Module>` | a feature module (file/route vs class) | `payment` / `PaymentModule` |
| `<model>` / `<Model>` | a data model/entity (field vs type) | `paymentMethod` / `PaymentMethod` |
| `<Enum>` / `<EnumValue>` | an enum and a member | `PaymentStatus` / `SUCCEEDED` |
| `<name>` / `<NAME>` | a generic identifier (kebab / SCREAMING) | `retry-limit` / `RETRY_LIMIT` |

Fixed names: `ResponseBase`, `DB_MODELS_SYMBOL`, and NestJS primitives (`@Injectable`, `@Module`, `@Inject`, `ConfigService`).

## Document structure

Convention docs follow **`### Rule` → `### Why` → `### How to apply` → `### Exceptions`** per topic. Principle lists are exempt.

## Contents

- [design-principles.md](design-principles.md) — SOLID + architectural principles.
- [file-conventions.md](file-conventions.md) — one artifact per file, directories per kind, naming.
- [code-conventions.md](code-conventions.md) — `ResponseBase` return envelope, absolute `src/` imports, `Symbol` injection tokens.
- [test-design.md](test-design.md) — how the test suite is structured; pick the layers that fit (unit / integration / contract).
