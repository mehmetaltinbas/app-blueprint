# Public access pattern

How public (unauthenticated) routes share code with authenticated ones without duplicating service logic. Read this when adding a new public endpoint or extending an existing one.

## Overview

Public-facing logic lives in the **existing services** (`<parent>` and `<child>` service functions), not in separate public service modules. Route separation happens at the routing layer via dedicated public route groups (`app/api/public/<feature>/`), and the services handle both contexts through two small patterns.

## The optional `userId` pattern

### Rule

Functions serving both contexts accept `userId: string | undefined`:

- **`userId` provided** — filter by ownership (`findOwned(userId, id)`).
- **`userId` undefined** — filter by visibility (`{ visibility: PUBLIC }`).

The choice cascades: `<child>Service.readById(undefined, id)` calls `<parent>Service.readById(undefined, <parent>Id)`, which enforces `visibility: PUBLIC`.

```ts
export function readById(userId: string | undefined, id: string): Promise<<Model>Response>
```

## The `isPublicAccess` flag pattern

### Rule

For credit-deducting functions, `userId` is always **required** — the authenticated caller pays — but ownership of the processed resources is skipped via a flag:

```ts
export function process(userId: string, dto: ProcessDto, isPublicAccess = false): Promise<ProcessResponse>
```

- **Authenticated route**: `process(userId, dto)` — default `false`.
- **Public route**: `process(userId, dto, true)` — resources read via the visibility filter.

## Exposing a subset of fields publicly

### Rule

A public route maps to a **public DTO** (`Public<Model>Dto`) carrying only the fields safe to expose. The public mapper is the single place that decides what's public.

## How to apply

1. Add the function to the existing service with a `userId: string | undefined` parameter.
2. When `userId` is undefined, filter by `visibility: PUBLIC`.
3. Add the route under `app/api/public/<feature>/`, passing `undefined` for `userId`.
4. If it needs auth (credit deduction), use the `isPublicAccess` flag instead.
