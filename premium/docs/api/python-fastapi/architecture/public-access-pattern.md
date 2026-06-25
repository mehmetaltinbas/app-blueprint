# Public access pattern

How public (unauthenticated) routes share code with authenticated ones without duplicating service logic. Read this when adding a new public endpoint or extending an existing one.

## Overview

Public-facing logic lives in the **existing services** (`<Parent>Service`, `<Child>Service`), not in separate public service classes. Route separation happens at the router layer via a dedicated public router, and the services handle both contexts through two small patterns.

## The optional `user_id` pattern

### Rule

Methods serving both contexts accept `user_id: int | None`:

- **`user_id` provided** — filter by ownership (`find_owned(user_id, id)`).
- **`user_id` is `None`** — filter by visibility (`Visibility.PUBLIC`).

The choice cascades: `<Child>Service.read_by_id(None, id)` calls `<Parent>Service.read_by_id(None, parent_id)`, which enforces `PUBLIC` visibility.

```python
async def read_by_id(self, user_id: int | None, id: int) -> <Model>Response: ...
```

## The `is_public_access` flag pattern

### Rule

For credit-deducting methods, `user_id` is always **required** — the authenticated caller pays — but ownership of the processed resources is skipped via a flag:

```python
async def process(self, user_id: int, payload: ProcessRequest, is_public_access: bool = False) -> ProcessResponse: ...
```

- **Authenticated router**: `process(user_id, payload)` — default `False`.
- **Public router**: `process(user_id, payload, is_public_access=True)`.

## Exposing a subset of fields publicly

### Rule

A public route declares a **public response schema** (`Public<Model>Response`) as its `response_model`, carrying only the fields safe to expose — not the full schema.

## How to apply

1. Add the method to the existing service with a `user_id: int | None` parameter.
2. When `user_id` is `None`, filter by `Visibility.PUBLIC`.
3. Add the route in the public router, passing `None` for `user_id`.
4. If it needs auth (credit deduction), use the `is_public_access` flag instead.
