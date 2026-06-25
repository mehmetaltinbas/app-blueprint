# TypeScript + Next.js

Conventions for a backend built on **Next.js (App Router) + TypeScript** — the API layer is **Route Handlers** (`app/api/<route>/route.ts`) and **Server Actions**, with all real logic in plain service functions. The docs are **database-agnostic**.

Next.js has **no DI container** — dependencies are imported modules, not injected providers — so the wiring rules differ from NestJS (see [code-conventions.md](code-conventions.md)). The *principles* are the same; the *idioms* are Next-native.

## Placeholders

| Slot | Replace with | Example |
| --- | --- | --- |
| `<feature>` | a feature folder | `payment`, `auth` |
| `<route>` | an API route segment | `payment/add` |
| `<model>` / `<Model>` | a data model/entity (field vs type) | `paymentMethod` / `PaymentMethod` |
| `<Enum>` / `<EnumValue>` | an enum and a member | `PaymentStatus` / `SUCCEEDED` |
| `<name>` / `<NAME>` | a generic identifier (kebab / SCREAMING) | `retry-limit` / `RETRY_LIMIT` |

Fixed names: `ResponseBase` (a type you define), Next.js primitives (`NextRequest`, `NextResponse`, `route.ts`, `page.tsx`).

## Document structure

Convention docs follow **`### Rule` → `### Why` → `### How to apply` → `### Exceptions`** per topic. Principle lists are exempt.

## Contents

- [design-principles.md](design-principles.md) — SOLID + architectural principles, Next-idiomatic.
- [file-conventions.md](file-conventions.md) — routing files vs. one-artifact-per-file library code; `@/` imports.
- [code-conventions.md](code-conventions.md) — the `ResponseBase` envelope over `NextResponse`, thin route handlers, single-instance client modules.
- [test-design.md](test-design.md) — how the test suite is structured; pick the layers that fit (unit / integration / contract).
