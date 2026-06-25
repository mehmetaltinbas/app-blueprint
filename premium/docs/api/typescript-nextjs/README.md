# API — TypeScript + Next.js

Conventions for the backend (`apps/api`) built on **Next.js (App Router) + TypeScript** — the API layer is **Route Handlers** (`app/api/<route>/route.ts`) and **Server Actions**, with all real logic in plain service functions. The docs are **database-agnostic**.

Next.js has **no DI container** — a shared dependency is a **single-instance module** you import, not an injected provider — so the wiring rules differ from NestJS (see [code-conventions.md](architecture/code-conventions.md)). The *principles* match the other stacks; the *idioms* are Next-native: route handlers, server actions, `@/` imports.

This is one backend stack; for the chooser and the alternatives, see the [api index](../README.md). For the (optional) cross-app contract and repository layout, see the [root README](../../../../README.md) and [shared/README.md](../../shared/README.md).

The docs are split into two buckets:

- **Architecture** — how the codebase is shaped: principles, patterns, and model/code/file conventions.
- **Testing** — how the test suite is designed and what it covers.

## Placeholders

Examples use **slots in angle brackets** that you replace with real names. The casing of the slot tells you the casing of the replacement.

| Slot | Replace with | Example replacement |
| --- | --- | --- |
| `<feature>` / `<Feature>` | a feature module vs. its class prefix | `payment` / `Payment` |
| `<route>` | an API route segment | `payment/add` |
| `<model>` / `<Model>` | a data model/entity (field vs type) | `paymentMethod` / `PaymentMethod` |
| `<ModelA>` / `<ModelB>` | two distinct models in an interaction | `Order` / `Customer` |
| `<Enum>` / `<EnumValue>` | an enum and a member | `PaymentStatus` / `SUCCEEDED` |
| `<name>` / `<NAME>` | a generic identifier (kebab file / SCREAMING const) | `retry-limit` / `RETRY_LIMIT` |

**Fixed, non-slot names** are only: `ResponseBase` (the one shared type this blueprint defines — see [code-conventions.md](architecture/code-conventions.md#responsebase)) and Next.js/Node names you don't own (`NextRequest`, `NextResponse`, `route.ts`, `page.tsx`).

## Document structure

Convention docs follow a standard skeleton: a title + one-paragraph intro, then one `## <Topic>` section per rule, each with **`### Rule` → `### Why` → `### How to apply` → `### Exceptions`** (omit a part when it doesn't apply). Principle/overview docs are lists by nature and don't use this skeleton.

## Architecture

- [design-principles.md](architecture/design-principles.md) — SOLID and architectural principles for a Next.js backend.
- [project-structure.md](architecture/project-structure.md) — Feature-first `src/features/`, thin `app/` routing, and a `src/shared/`.
- [module-structure.md](architecture/module-structure.md) — Primary route handler/service per feature; secondary ones in sub-folders.
- [module-model-ownership.md](architecture/module-model-ownership.md) — Every model (and its repository) is owned by one feature's service; others go through that service.
- [data-access.md](architecture/data-access.md) — A repository per model behind an interface, instantiated once and imported by its owner service.
- [database-models.md](architecture/database-models.md) — Foreign-key naming (`<relation>` in code, `<relation>Id` on the wire), the serialization transform, enum fields from the TypeScript enum.
- [strategy-pattern.md](architecture/strategy-pattern.md) — Strategy + Factory + Registry (a barrel array → a `Map`) replacing enum-driven `switch` chains.
- [public-access-pattern.md](architecture/public-access-pattern.md) — Sharing services between authenticated and public routes via an optional `userId` and an `isPublicAccess` flag.
- [code-conventions.md](architecture/code-conventions.md) — Service functions return a type extending `ResponseBase`; thin handlers over `NextResponse`; single-instance client modules; `@/` imports.
- [file-conventions.md](architecture/file-conventions.md) — Routing files vs. one-export-per-file library code; naming.
- [no-hardcoded-values.md](architecture/no-hardcoded-values.md) — Configurable values via a typed config module sourced from env; required model fields with no default for per-entity values.

## Testing

- [test-design.md](testing/test-design.md) — Layered: unit for pure logic, route-handler integration against a real database, Playwright e2e for flows, and a thin contract layer. Use whichever fit.
