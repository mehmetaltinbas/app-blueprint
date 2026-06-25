# Code conventions

Cross-cutting rules for a FastAPI codebase.

## Service method return types

### `ResponseBase`

`ResponseBase` is the shared envelope every service result extends — the **one fixed type these docs define**. It lives in `app/shared/` and carries nothing domain-specific:

```python
# app/shared/response_base.py
from pydantic import BaseModel

class ResponseBase(BaseModel):
    is_success: bool
    message: str
```

- `is_success` — whether the operation succeeded; the router branches on it.
- `message` — a human-readable result; logging and the exception handler read the same field.

### Rule

Every public service method returns either `ResponseBase` or a schema that **extends** it with the operation's data. The path operation declares that schema as its `response_model`.

```python
class Create<Model>Response(ResponseBase):
    created_<model>: <Model>Schema

# service
async def create(self, payload: Create<Model>Request) -> Create<Model>Response:
    row = await self._repository.create(...)
    return Create<Model>Response(is_success=True, message="<Model> created.", created_<model>=<Model>Schema.model_validate(row))
```

## Dependency injection via `Depends`

### Rule

Dependencies — the session, the current user, a service, an external client — are provided by a **dependency function** and injected with `Depends`. Define the provider **once** and inject it everywhere; never construct a client inside business logic, and never reach for a module-level singleton with side effects.

```python
@router.post("/<route>", response_model=Create<Model>Response, status_code=201)
async def create(payload: Create<Model>Request, service: <Feature>Service = Depends(get_<feature>_service)):
    return await service.create(payload)
```

### Why

- One provider is the single source for a dependency's construction and config — trivially overridden in tests with `app.dependency_overrides`.
- Injecting a protocol-typed dependency keeps services testable and provider-agnostic (DIP).

## Strict typing

### Rule

Type every parameter, return, and attribute; run a type checker (mypy/pyright) in CI. Prefer Pydantic models / dataclasses for domain data over bare dicts.

## Exceptions

- A strategy factory's `resolve(...)` returns a strategy protocol, not a `ResponseBase` — internal plumbing, not an operation result. See [strategy-pattern.md](strategy-pattern.md).
