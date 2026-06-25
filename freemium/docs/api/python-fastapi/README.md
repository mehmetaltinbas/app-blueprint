# Python + FastAPI

Conventions for a **Python + FastAPI** backend organized as **one package per feature**: an `APIRouter` per feature, **Pydantic** schemas for I/O, and **`Depends`-based** dependency injection. The docs are **database-agnostic**.

The *principles* match the other stacks; the *idioms* are Pythonic — `snake_case`, Pydantic models, `Depends`, and `response_model`.

## Placeholders

| Slot | Replace with | Example |
| --- | --- | --- |
| `<feature>` | a feature package | `payment`, `auth` |
| `<model>` / `<Model>` | an entity (snake field/var vs PascalCase class) | `payment_method` / `PaymentMethod` |
| `<Enum>` / `<EnumValue>` | an enum and a member | `PaymentStatus` / `SUCCEEDED` |
| `<name>` / `<NAME>` | a generic identifier (snake / SCREAMING) | `retry_limit` / `RETRY_LIMIT` |

Fixed names: `ResponseBase` (a Pydantic model you define) and FastAPI/Pydantic primitives (`APIRouter`, `Depends`, `BaseModel`).

## Document structure

Convention docs follow **`### Rule` → `### Why` → `### How to apply` → `### Exceptions`** per topic. Principle lists are exempt.

## Contents

- [design-principles.md](design-principles.md) — SOLID + architectural principles, FastAPI-idiomatic.
- [file-conventions.md](file-conventions.md) — one artifact per module, packages per kind, `snake_case`, minimal `__init__.py`.
- [code-conventions.md](code-conventions.md) — the `ResponseBase` Pydantic envelope, absolute imports, `Depends` injection.
- [test-design.md](test-design.md) — how the test suite is structured; pick the layers that fit (unit / integration / contract).
