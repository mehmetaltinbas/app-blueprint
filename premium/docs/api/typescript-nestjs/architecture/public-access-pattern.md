# Public access pattern

How public (unauthenticated) routes share code with authenticated routes without duplicating service logic. Read this when adding a new public endpoint or extending an existing one.

## Overview

Public-facing logic lives in the **existing services** (`<Parent>Service`, `<Child>Service`), not in separate public service classes. Route separation happens at the controller layer via dedicated public controllers (`Public<Parent>Controller`, `Public<Child>Controller`), and the services handle both contexts through two small patterns: an optional `userId` parameter and an `isPublicAccess` flag for credit-deducting flows.

## The `userId?: string` pattern

### Rule

Methods that serve both authenticated and public contexts accept `userId: string | undefined`:

- **`userId` provided** — filters by ownership (`{ userId }`).
- **`userId` undefined** — filters by visibility (`{ visibility: <Visibility>.PUBLIC }`).

The choice cascades naturally: `<Child>Service.readById(undefined, id)` calls `<Parent>Service.readById(undefined, <parent>Id)`, which enforces `visibility: PUBLIC` on the parent.

### How to apply

```ts
<Parent>Service.readById(userId: string | undefined, id: string)
<Child>Service.readById(userId: string | undefined, id: string)
<Child>Service.readAllBy<Parent>Id(userId: string | undefined, <parent>Id: string)
```

## The `isPublicAccess` flag pattern

### Rule

For credit-deducting methods, `userId` is always **required** — the authenticated caller pays — but ownership of the resources being processed should be skipped. An `isPublicAccess` flag controls this:

```ts
process(userId: string, dto: ProcessDto, isPublicAccess = false)
processFiles(userId: string, <parent>Id: string, files: Express.Multer.File[], isPublicAccess = false)
```

- **Authenticated controller**: `process(user.sub, dto)` — default `false`.
- **Public controller**: `process(user.sub, dto, true)` — resources are read via the visibility filter.

## `PUBLIC_<MODEL>_FIELDS`

### Rule

A constant defines which `<Model>` fields are exposed publicly. To add a new public field:

1. Add the field to the `Public<Model>` type.
2. Add the field name to `PUBLIC_<MODEL>_FIELDS`.

```ts
export const PUBLIC_<MODEL>_FIELDS: (keyof Omit<Public<Model>, keyof <BaseDocument>>)[] = [
    '<fieldA>',
    '<fieldB>',
];
```

Typing the constant as `(keyof Omit<Public<Model>, keyof <BaseDocument>>)[]` makes TypeScript flag any field in the array that isn't on the type.

## How to apply — adding a new public-facing method

1. Add the method to the existing service with a `userId: string | undefined` parameter.
2. When `userId` is undefined, filter by `visibility: PUBLIC` instead of ownership.
3. Add a route in the public controller that calls the service with `undefined` for `userId`.
4. If the method needs auth (e.g. for credit deduction), use the `isPublicAccess` flag pattern instead.
