# API — Java + Spring Boot

Conventions for the backend (`apps/api`) built with **Java + Spring Boot**, organized as **one package per feature** with the standard `@RestController` → `@Service` → `@Repository` layering. The docs are **database-agnostic** in spirit; examples use **Spring Data JPA**.

This is one backend stack; for the chooser and the alternative (TypeScript + NestJS), see the [api index](../README.md). For the repository-wide layout and the cross-app `shared/` module, see the [root README](../../../../README.md) and [shared/README.md](../../shared/README.md).

The docs are split into two buckets:

- **Architecture** — how the codebase is shaped: principles, patterns, and model/code/file conventions.
- **Testing** — how the test suite is designed and what it covers.

## Placeholders

Examples use **slots in angle brackets** that you replace with real names. The casing of the slot tells you the casing of the replacement.

| Slot | Replace with | Example replacement |
| --- | --- | --- |
| `<feature>` / `<Feature>` | a feature package vs. its class prefix | `payment` / `Payment` |
| `<model>` / `<Model>` | an entity (field/var vs class) | `paymentMethod` / `PaymentMethod` |
| `<ModelA>` / `<ModelB>` | two distinct entities in an interaction | `Order` / `Customer` |
| `<Enum>` / `<EnumValue>` | an enum and a member | `PaymentStatus` / `SUCCEEDED` |
| `<name>` / `<NAME>` | a generic identifier (camel / SCREAMING) | `retryLimit` / `RETRY_LIMIT` |

**Fixed, non-slot names** are only: `ResponseBase` (the one shared type this blueprint defines — see [code-conventions.md](architecture/code-conventions.md#responsebase)) and Spring/Java framework names you don't own (`@RestController`, `@Service`, `@Repository`, `@Component`, `@Configuration`, `@ConfigurationProperties`, `@Qualifier`, `JpaRepository`, …).

## Document structure

Convention docs follow a standard skeleton: a title + one-paragraph intro, then one `## <Topic>` section per rule, each with **`### Rule` → `### Why` → `### How to apply` → `### Exceptions`** (omit a part when it doesn't apply). Principle/overview docs are lists by nature and don't use this skeleton.

## Architecture

- [design-principles.md](architecture/design-principles.md) — SOLID and architectural principles for a Spring Boot layered codebase.
- [project-structure.md](architecture/project-structure.md) — Feature-first packages: one package per feature, plus a `shared/` package.
- [module-structure.md](architecture/module-structure.md) — Primary controller/service per feature; secondary ones in sub-packages.
- [module-model-ownership.md](architecture/module-model-ownership.md) — Every entity (and its repository) is owned by one feature's service; others go through that service.
- [data-access.md](architecture/data-access.md) — Spring Data repositories, constructor injection, and how a service reaches only its own repository.
- [database-models.md](architecture/database-models.md) — JPA entities, foreign-key naming (entity vs `<relation>Id` on the wire), DTO mapping, enum columns from the Java enum.
- [strategy-pattern.md](architecture/strategy-pattern.md) — Strategy + Factory using Spring's auto-wired `List`/`Map` of beans, replacing enum-driven `switch` chains.
- [public-access-pattern.md](architecture/public-access-pattern.md) — Sharing services between authenticated and public endpoints via an optional `userId` and an `isPublicAccess` flag.
- [code-conventions.md](architecture/code-conventions.md) — Service methods return a type implementing `ResponseBase`; constructor injection by type; qualify with typed constants, never field injection.
- [file-conventions.md](architecture/file-conventions.md) — One public class per file (enforced by Java); package-by-kind inside a feature; naming.
- [no-hardcoded-values.md](architecture/no-hardcoded-values.md) — Configurable values via `@ConfigurationProperties`/`application.yml`; required entity fields with no default for per-entity values.

## Testing

- [test-design.md](testing/test-design.md) — Integration-first: the real Spring context against a real database (Testcontainers), third-party beans stubbed with `@MockBean`. One spec per endpoint; factories and fixtures for setup.
