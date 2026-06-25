# Shared module

The **single source of truth** for anything that crosses an app boundary — above all, the **API contract** (the request/response shapes the backend serves and every client calls). Define it once; consume it everywhere; the apps can never drift.

> **Topology is optional.** This concern matters whenever a contract is shared between a backend and one or more clients — it does **not** require a monorepo. Host the shared code however your setup suits:
> - a **monorepo** package (`shared/`) every app imports — the simplest case, used in these examples;
> - a **published package** (npm / Maven / Composer / …) per-repo if your apps live in separate repositories;
> - **generated clients** from a single schema (OpenAPI / protobuf) when apps don't share a language.
>
> The folder layout below assumes a monorepo for concreteness; the *rule* — one definition of the contract, imported by all — is what's load-bearing, not the hosting choice. If you have a single combined app and no second consumer, you don't need this at all.
>
> **See [topology.md](topology.md)** for the four hosting options (monorepo, published package, codegen, single app) and a decision table for picking one.

## Placeholders

Examples use **slots in angle brackets** that you replace with real names. The casing of the slot tells you the casing of the replacement.

| Slot | Replace with | Example replacement |
| --- | --- | --- |
| `<feature>` | a feature the contract belongs to | `payment`, `auth` |
| `<Action>` | an operation/endpoint | `CreatePayment` |
| `<Model>` / `<model>` | a data model/entity | `Payment` / `payment` |
| `<Enum>` / `<EnumValue>` | an enum and a member | `PaymentStatus` / `SUCCEEDED` |
| `<name>` / `<Name>` / `<NAME>` | a generic identifier (kebab / Pascal / SCREAMING) | `retry-limit` / `RetryPolicy` / `RETRY_LIMIT` |

## Document structure

Convention sections follow a standard skeleton: **`### Rule` → `### Why` → `### How to apply` → `### Exceptions`** (omit a part only when it doesn't apply).

## What lives here

```
shared/
  contracts/<feature>/        request/response DTOs — the API contract
  enums/                      enums shared across apps
  types/                      types/interfaces shared across apps
  constants/                  constants shared across apps
  utils/                      pure, dependency-free utility functions
```

Only put something in `shared/` when **more than one app** needs it. Code used by a single app stays in that app. `shared/` must stay free of app-specific or framework-specific dependencies — it's plain TypeScript that any app can import.

## The API contract is defined once, in `shared/`

### Rule

Every request and response shape exchanged between the backend and a client is defined **once** as a DTO under `shared/contracts/<feature>/`, and imported by every side:

- `apps/api` uses it as the controller's body/response type (and validates against it).
- `apps/ui` (and `apps/mobile-ui`) type their API calls with the same DTO.

No app ever re-declares a payload shape locally.

### Why

- **No drift.** The server and every client share one definition; a field can't exist on one side and be missing on the other.
- **One edit to change a contract.** Rename a field or add one in `shared/`, and the type checker flags every affected call site in every app at once.
- **The contract is reviewable in isolation** — the API surface lives in one place, not scattered across controllers and client wrappers.

### How to apply

```ts
// shared/contracts/<feature>/<action>-request.dto.ts
export interface <Action>RequestDto {
    <relation>Id: string;
    amount: number;
}

// shared/contracts/<feature>/<action>-response.dto.ts
export interface <Action>ResponseDto {
    id: string;
    status: <Enum>;
}
```

```ts
// apps/api — controller types its handler with the shared DTO
@Post('<feature>/<action>')
async <action>(@Body() body: <Action>RequestDto): Promise<<Action>ResponseDto> { ... }
```

```ts
// apps/ui — the client method types the call with the same DTO
<action>(body: <Action>RequestDto): Promise<<Action>ResponseDto> { ... }
```

- DTO field names follow the **wire** naming convention (e.g. foreign keys as `<relation>Id`) — see [api/.../database-models.md](../api/typescript-nestjs/architecture/database-models.md).
- Enums referenced by a contract live in `shared/enums/` so both sides import the same values, never a duplicated string union.

### Exceptions

- **Purely internal types** that never cross the wire (a service's internal return shape, a UI-only view model) stay in the owning app, not in `shared/`.

## File conventions

`shared/` follows the same **one-artifact-per-file** rule and directory layout as the apps — one DTO, enum, type, constant, or util per file; no barrels. See [api/.../file-conventions.md](../api/typescript-nestjs/architecture/file-conventions.md).
