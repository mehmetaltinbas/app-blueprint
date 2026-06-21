# API — TypeScript + NestJS

Conventions for the backend (`apps/api`) — a **TypeScript + NestJS** service organized as **one module per feature**. The docs are **database-agnostic** — they describe the shape of the code, not a specific ORM/ODM or database.

This is one backend stack; for the chooser and the alternative (Java + Spring Boot), see the [api index](../README.md). For the repository-wide layout and the cross-app `shared/` module (where the API request/response contracts live as the single source — see [shared/README.md](../../shared/README.md)), see the [root README](../../../../README.md).

The docs are split into two buckets:

- **Architecture** — how the codebase is shaped: principles, patterns, and code/file/model conventions.
- **Testing** — how the test suite is designed and what it covers.

Read a doc before suggesting structural changes in its area. When the answer to "where does this rule live?" is ambiguous, check this index first.

## Placeholders

Examples use **slots in angle brackets** that you replace with real names from your codebase. A slot is never a real identifier — it marks where one of yours goes. The casing of the slot tells you the casing of the replacement.

| Slot | Replace with | Example replacement |
| --- | --- | --- |
| `<module>` | a feature module, in file/folder/route form | `payment`, `auth` |
| `<Module>` | the same module, in class/type form | `PaymentModule`, `PaymentService` |
| `<model>` | a data model/entity, as a field, variable, or relation key | `paymentMethod` |
| `<Model>` | the same model, as a type/class | `PaymentMethod`, `PaymentMethodDocument` |
| `<ModuleA>` / `<ModuleB>` | two distinct modules in an interaction | `OrderModule` / `CustomerModule` |
| `<Enum>` / `<EnumValue>` | an enum type and one of its members | `PaymentStatus` / `SUCCEEDED` |
| `<name>` / `<Name>` / `<NAME>` | a generic identifier (kebab file / PascalCase type / SCREAMING constant) | `retry-limit` / `RetryPolicy` / `RETRY_LIMIT` |

**The only fixed, non-slot identifiers in these docs are:**

- `ResponseBase` — the one shared type this blueprint defines (see [code-conventions.md](architecture/code-conventions.md#responsebase)).
- `DB_MODELS_SYMBOL` — the prescribed injection-token Symbol for the data-access provider, `Symbol('DB_MODELS')`, defined once and imported everywhere (see [database-provider.md](architecture/database-provider.md)). Injection tokens are Symbols, not strings (see [code-conventions.md](architecture/code-conventions.md#injection-tokens-are-symbols-declared-once)).
- Framework/library names you don't own — NestJS decorators and primitives (`@Injectable`, `@Module`, `ConfigService`, `OnModuleInit`, `ModuleRef`, `@Cron`, …) and the test stack (Jest, `supertest`).

> When extending these docs, keep this convention: anything you'd name yourself is a `<slot>`; only `ResponseBase`, `DB_MODELS_SYMBOL`, and framework identifiers appear as fixed names.

## Document structure

Convention docs in these folders follow a standard skeleton so they read consistently and are easy to extend. When adding or editing a doc, keep to it:

1. **Title + one-paragraph intro** — what the doc covers and when to read it.
2. One **`## <Topic>`** section per rule the doc establishes. Inside each, in this order (omit a part only when it genuinely doesn't apply):
   - **`### Rule`** — the convention itself, stated imperatively.
   - **`### Why`** — the reasoning; what breaks without it.
   - **`### How to apply`** — concrete steps or a code example.
   - **`### Exceptions`** — where the rule legitimately doesn't hold.

Short single-rule docs may use the four `###` headings directly under the title without a `## <Topic>` wrapper. Principle/overview docs (e.g. [design-principles.md](architecture/design-principles.md)) are lists by nature and don't use this skeleton.

## Architecture

- [design-principles.md](architecture/design-principles.md) — SOLID and architectural principles every change in `src/` is measured against. Points to the patterns docs for OCP (strategy) and SoC (module-per-feature).
- [project-structure.md](architecture/project-structure.md) — Feature-first source tree: one self-contained module per feature under `src/`, plus a single `src/shared/` for cross-cutting code.
- [module-model-ownership.md](architecture/module-model-ownership.md) — Every data model is owned by exactly one module's service. Other services go through that owner, never touch the foreign model directly.
- [database-provider.md](architecture/database-provider.md) — The single data-access provider (`DB_MODELS_SYMBOL`) that exposes every data model under one injection token, and how services inject only the slice they own.
- [strategy-pattern.md](architecture/strategy-pattern.md) — Strategy + Factory + Barrel replaces enum-driven `switch` / `if-else` chains. Covers adding a new implementation, adding a new family, and when not to write pass-through wrappers.
- [module-structure.md](architecture/module-structure.md) — Primary controller/service live at the module root; secondary ones are grouped under `controllers/` and `services/`.
- [public-access-pattern.md](architecture/public-access-pattern.md) — How public (unauthenticated) routes share services with authenticated ones via the `userId?: string` parameter and the `isPublicAccess` flag.
- [database-models.md](architecture/database-models.md) — Foreign-key naming (`<relation>` in code, `<relation>Id` on the wire), the required serialization transform, enum fields sourced from `Object.values(<Enum>)`.
- [code-conventions.md](architecture/code-conventions.md) — Service methods return a type extending `ResponseBase`. All imports are absolute (`src/...`), never `./` or `../`.
- [file-conventions.md](architecture/file-conventions.md) — One util per `*.util.ts`, one constant per `*.constant.ts`, no barrels. Constants and utils live in dedicated module directories, never as class properties.
- [no-hardcoded-values.md](architecture/no-hardcoded-values.md) — Currencies, locales, URLs, and any other configurable values must not be hardcoded. Required model fields with no `default` for per-entity values; `ConfigService` for app-wide values.

## Testing

- [test-design.md](testing/test-design.md) — End-to-end first: real Nest app, real database, in-memory stubs for third-party SDKs. One spec per endpoint; factories and fixtures for setup; explicit no-mocks stance.
