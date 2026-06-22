# Public access pattern

How public (unauthenticated) routes share code with authenticated ones without duplicating service logic. Read this when adding a new public endpoint or extending an existing one.

## Overview

Public-facing logic lives in the **existing services** (`<Parent>Service`, `<Child>Service`), not in separate public service classes. Route separation happens at the controller/router layer via dedicated public controllers (`public-<parent>.controller.ts`), and the services handle both contexts through two small patterns: an optional `userId` and an `isPublicAccess` flag.

## The optional `userId` pattern

### Rule

Methods serving both contexts accept `userId: string | undefined`:

- **`userId` provided** — filter by ownership (`findOwned(userId, id)`).
- **`userId` undefined** — filter by visibility (`{ visibility: PUBLIC }`).

The choice cascades: `<Child>Service.readById(undefined, id)` calls `<Parent>Service.readById(undefined, <parent>Id)`, which enforces `visibility: PUBLIC` on the parent.

```ts
readById(userId: string | undefined, id: string): Promise<<Model>Response>
```

## The `isPublicAccess` flag pattern

### Rule

For credit-deducting methods, `userId` is always **required** — the authenticated caller pays — but ownership of the processed resources is skipped via a flag:

```ts
process(userId: string, dto: ProcessDto, isPublicAccess = false): Promise<ProcessResponse>
```

- **Authenticated controller**: `process(userId, dto)` — default `false`.
- **Public controller**: `process(userId, dto, true)` — resources read via the visibility filter.

## Exposing a subset of fields publicly

### Rule

A public endpoint maps to a **public DTO** (`Public<Model>Dto`) carrying only the fields safe to expose — not the full response DTO. The public mapper is the single place that decides what's public.

## How to apply — a new public-facing method

1. Add the method to the existing service with a `userId: string | undefined` parameter.
2. When `userId` is undefined, filter by `visibility: PUBLIC` instead of ownership.
3. Add the route in the public router/controller, passing `undefined` for `userId`.
4. If it needs auth (credit deduction), use the `isPublicAccess` flag instead.
