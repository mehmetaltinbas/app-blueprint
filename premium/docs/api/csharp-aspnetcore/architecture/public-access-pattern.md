# Public access pattern

How public (unauthenticated) endpoints share code with authenticated ones without duplicating service logic. Read this when adding a new public endpoint or extending an existing one.

## Overview

Public-facing logic lives in the **existing services** (`<Parent>Service`, `<Child>Service`), not in separate public service classes. Route separation happens at the controller layer via dedicated public controllers (`Public<Parent>Controller`, `Public<Child>Controller`), and the services handle both contexts through two small patterns: an optional `userId` and an `isPublicAccess` flag.

## The optional `userId` pattern

### Rule

Methods serving both contexts accept a nullable `long? userId`:

- **`userId` present** — filter by ownership (`FindByIdAndUserIdAsync(...)`).
- **`userId` null** — filter by visibility (`FindByIdAndVisibilityAsync(id, Visibility.Public)`).

The choice cascades: `<Child>Service.ReadByIdAsync(null, id)` calls `<Parent>Service.ReadByIdAsync(null, parentId)`, which enforces `Public` visibility on the parent.

```csharp
public Task<<Model>Response> ReadByIdAsync(long? userId, long id) { ... }
```

## The `isPublicAccess` flag pattern

### Rule

For credit-deducting methods, `userId` is always **required** — the authenticated caller pays — but ownership of the processed resources is skipped via a boolean flag:

```csharp
public Task<ProcessResponse> ProcessAsync(long userId, ProcessRequest request, bool isPublicAccess) { ... }
```

- **Authenticated controller**: `ProcessAsync(userId, request, false)`.
- **Public controller**: `ProcessAsync(userId, request, true)` — resources read via the visibility filter.

## Exposing a subset of fields publicly

### Rule

A public endpoint returns a **public DTO** (`Public<Model>Response`) carrying only the fields safe to expose — not the full response DTO. The mapper to the public DTO is the single place that decides what's public.

## How to apply — a new public-facing method

1. Add the method to the existing service with a nullable `userId` parameter.
2. When `userId` is null, filter by `Visibility = Public` instead of ownership.
3. Add the route in the public controller, passing `null` for `userId`.
4. If it needs auth (credit deduction), use the `isPublicAccess` flag instead.
