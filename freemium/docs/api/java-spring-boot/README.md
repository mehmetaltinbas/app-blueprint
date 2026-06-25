# Java + Spring Boot

Conventions for a **Java + Spring Boot** backend organized as **one package per feature**, with the standard `@RestController` → `@Service` → `@Repository` layering. Examples use Spring Data JPA.

## Placeholders

| Slot | Replace with | Example |
| --- | --- | --- |
| `<feature>` / `<Feature>` | a feature package vs. class prefix | `payment` / `Payment` |
| `<model>` / `<Model>` | an entity (field/var vs class) | `paymentMethod` / `PaymentMethod` |
| `<Enum>` / `<EnumValue>` | an enum and a member | `PaymentStatus` / `SUCCEEDED` |
| `<name>` / `<NAME>` | a generic identifier (camel / SCREAMING) | `retryLimit` / `RETRY_LIMIT` |

Fixed names: `ResponseBase` and Spring/Java framework names (`@RestController`, `@Service`, `@Repository`, `@Component`, `JpaRepository`, `@Qualifier`).

## Document structure

Convention docs follow **`### Rule` → `### Why` → `### How to apply` → `### Exceptions`** per topic. Principle lists are exempt.

## Contents

- [design-principles.md](design-principles.md) — SOLID + architectural principles for a Spring Boot layered codebase.
- [file-conventions.md](file-conventions.md) — one public type per file, package-by-kind inside a feature, naming.
- [code-conventions.md](code-conventions.md) — the `ResponseBase` envelope, constructor injection by type, qualifier constants.
- [test-design.md](test-design.md) — how the test suite is structured; pick the layers that fit (unit / integration / contract).
