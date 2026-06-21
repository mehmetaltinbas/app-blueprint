# Code conventions

Cross-cutting rules for a FastAPI codebase.

## Service results use a `ResponseBase` envelope

### `ResponseBase`

Every service return shape extends a shared Pydantic base — the one fixed type these docs define:

```python
# app/shared/schemas/response_base.py
from pydantic import BaseModel

class ResponseBase(BaseModel):
    is_success: bool
    message: str
```

### Rule

A service returns either `ResponseBase` or a subclass that adds the operation's data fields. Path operations declare that subclass as their `response_model`.

### How to apply

```python
# app/<feature>/schemas/create_<model>_response.py
from app.shared.schemas.response_base import ResponseBase

class Create<Model>Response(ResponseBase):
    created_<model>: <Model>

# app/<feature>/services/<feature>_service.py
async def create_<model>(data: Create<Model>Request) -> Create<Model>Response:
    <model> = await repo.create(data)
    return Create<Model>Response(is_success=True, message="<Model> created.", created_<model>=<model>)

# app/<feature>/routers/<feature>.py
@router.post("/<route>", response_model=Create<Model>Response, status_code=201)
async def create(data: Create<Model>Request):
    return await create_<model>(data)
```

Wire field names are `snake_case` (Pydantic's default).

## Imports

### Rule

Absolute imports from the app root package, never relative `..`.

```python
from app.<feature>.services.<feature>_service import create_<model>
```

## Dependency injection via `Depends`

### Rule

Dependencies — the DB session, the current user, an external client — are provided by a **dependency function** and injected with `Depends`. Define the provider **once** and inject it everywhere; never construct a client inline inside business logic.

### Why

- One provider is the single source for that dependency's construction and config — easy to override in tests with `app.dependency_overrides`.
- Injecting a protocol-typed dependency (not a concrete client) keeps services testable and provider-agnostic (DIP).

### How to apply

```python
# app/shared/dependencies/db.py — one provider, reused everywhere
async def get_db() -> AsyncIterator[Db]:
    async with db_session() as session:
        yield session

# path operation injects it
@router.post("/<route>")
async def create(data: Create<Model>Request, db: Db = Depends(get_db)):
    return await create_<model>(db, data)
```

```python
# ❌ a client constructed inside business logic — forks config, can't be overridden
client = make_client(settings.url)
```

