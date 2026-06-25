# PHP + Laravel

Conventions for a **PHP + Laravel** backend organized as **one module per feature**, with the standard controller → service → model (Eloquent) layering. Examples use Eloquent, Form Requests, and API Resources.

## Placeholders

| Slot | Replace with | Example |
| --- | --- | --- |
| `<feature>` / `<Feature>` | a feature module vs. class prefix | `payment` / `Payment` |
| `<model>` / `<Model>` | an Eloquent model (var/relation vs class) | `paymentMethod` / `PaymentMethod` |
| `<Enum>` / `<EnumValue>` | an enum and a case | `PaymentStatus` / `Succeeded` |
| `<name>` / `<NAME>` | a generic identifier (camel / SCREAMING) | `retryLimit` / `RETRY_LIMIT` |

Fixed names: `ResponseBase` and Laravel/PHP framework names (`Controller`, `Model`, `FormRequest`, `JsonResource`, `ServiceProvider`, `config()`).

## Document structure

Convention docs follow **`### Rule` → `### Why` → `### How to apply` → `### Exceptions`** per topic. Principle lists are exempt.

## Contents

- [design-principles.md](design-principles.md) — SOLID + architectural principles for a Laravel layered codebase.
- [file-conventions.md](file-conventions.md) — one class per file (PSR-4), namespace-by-kind inside a feature, naming.
- [code-conventions.md](code-conventions.md) — the `ResponseBase` envelope, constructor injection, binding interfaces in a provider.
- [test-design.md](test-design.md) — how the test suite is structured; pick the layers that fit (unit / integration / contract).
