# Public access pattern

How public (unauthenticated) routes share code with authenticated ones without duplicating service logic. Read this when adding a new public endpoint or extending an existing one.

## Overview

Public-facing logic lives in the **existing services** (`<Parent>Service`, `<Child>Service`), not in separate public service types. Route separation happens at the handler layer via dedicated public handlers (`public_handler.go`), and the services handle both contexts through two small patterns: an optional `userId` and an `isPublicAccess` flag.

## The optional `userId` pattern

### Rule

Methods serving both contexts accept a `userId string` that may be empty:

- **`userId` non-empty** — filter by ownership (`FindOwned(ctx, userId, id)`).
- **`userId` empty** — filter by visibility (`Visibility == VisibilityPublic`).

The choice cascades: `<Child>Service.ReadById(ctx, "", id)` calls `<Parent>Service.ReadById(ctx, "", <parent>Id)`, which enforces `Visibility == VisibilityPublic` on the parent.

```go
func (s *<Feature>Service) ReadById(ctx context.Context, userId, id string) (<Model>Response, error)
```

## The `isPublicAccess` flag pattern

### Rule

For credit-deducting methods, `userId` is always **required** — the authenticated caller pays — but ownership of the processed resources is skipped via a flag:

```go
func (s *<Feature>Service) Process(ctx context.Context, userId string, dto ProcessDto, isPublicAccess bool) (ProcessResponse, error)
```

- **Authenticated handler**: `Process(ctx, userId, dto, false)`.
- **Public handler**: `Process(ctx, userId, dto, true)` — resources read via the visibility filter.

## Exposing a subset of fields publicly

### Rule

A public endpoint maps to a **public DTO** (`Public<Model>Dto`) carrying only the fields safe to expose — not the full response DTO. The public mapper is the single place that decides what's public.

## How to apply — a new public-facing method

1. Add the method to the existing service with a `userId string` parameter that may be empty.
2. When `userId` is empty, filter by `Visibility == VisibilityPublic` instead of ownership.
3. Add the route in the public handler, passing `""` for `userId`.
4. If it needs auth (credit deduction), use the `isPublicAccess` flag instead.
