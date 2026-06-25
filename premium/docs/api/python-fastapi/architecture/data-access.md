# Data access

How persistence is reached: a **repository per model**, with the database **session injected via `Depends`**. Business logic depends on a repository, not on raw queries or the session scattered through routers.

## Rule

Each model has one **repository** owned by its feature's service (see [module-model-ownership.md](module-model-ownership.md)). The session comes from a single `Depends` provider; the service receives the repository (built in a provider), uses only its own, and routers never query directly.

```python
# shared/database.py — one engine + session factory
async def get_session() -> AsyncIterator[AsyncSession]:
    async with SessionLocal() as session:
        yield session

# <feature>/repository.py — the ONLY place queries live
class <Feature>Repository:
    def __init__(self, session: AsyncSession):
        self._session = session
    async def find_by_id(self, id: int) -> <Model> | None: ...
    async def find_owned(self, user_id: int, id: int) -> <Model> | None: ...

# <feature>/dependencies.py — wire service ← repository ← session
def get_<feature>_service(session: AsyncSession = Depends(get_session)) -> <Feature>Service:
    return <Feature>Service(<Feature>Repository(session))
```

## Why

- **One persistence seam per model.** Query logic lives in its repository; changing how a model is fetched touches one file.
- **`Depends` is the single wiring point** — overriding `get_session`/`get_<feature>_service` in tests swaps the real DB for a test one with no monkeypatching.
- A protocol-typed repository keeps the service testable with an in-memory fake.

## How to apply

- Expose intent-named methods (`find_owned`, `exists_by_email`), not a generic `execute(sql)`.
- Wrap multi-write operations in a transaction inside the service (`async with session.begin()`).
- Return a [`ResponseBase`](code-conventions.md#responsebase) type from service methods, not the raw model.

## Exceptions

- **Cross-cutting infrastructure** (a `clean_db` helper, a migration/seed command) may touch multiple models. It's infra, not domain code, and is exempt.
