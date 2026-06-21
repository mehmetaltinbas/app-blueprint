# Data access

How persistence is reached: **Eloquent through a feature's service**, with collaborators injected by the container. Business logic depends on the owning service, not on raw queries scattered through controllers.

## Rule

Each model is queried and written **only inside its owner service** (see [module-model-ownership.md](module-model-ownership.md)). Reusable query conditions live as **Eloquent query scopes** on the model; the service composes them. Controllers never call Eloquent directly.

```php
// <Feature>/<Model>.php — scopes encapsulate query conditions
public function scopeOwnedBy(Builder $q, int $userId): Builder
{
    return $q->where('user_id', $userId);
}

// <Feature>/<Feature>Service.php
public function readById(?int $userId, int $id): <Model>Result
{
    $model = <Model>::query()
        ->when($userId !== null, fn ($q) => $q->ownedBy($userId))
        ->findOrFail($id);
    return <Model>Result::fromModel($model);
}
```

## Why

- **One persistence seam per model.** Query logic for a model lives in its scopes and its owner service; changing how it's fetched touches one place.
- **Scopes keep conditions DRY and named** — `ownedBy($userId)` reads better than a repeated `where('user_id', …)` and can't drift between call sites.
- **Constructor injection** of collaborators (other services, clients) makes dependencies explicit and resolvable by the container, and stub-able in tests.

## How to apply

- Put reusable `where`/ordering logic in **query scopes**, not duplicated in callers.
- Wrap multi-write operations in a transaction (`DB::transaction(...)`) inside the service.
- Return a [`ResponseBase`](code-conventions.md#responsebase) type (or a result DTO) from public service methods, and an **API Resource** shapes the wire output — never return a raw model to the controller's JSON.

## Exceptions

- **Cross-cutting infrastructure** (a `cleanDb` test helper, a batch/seed command) may touch multiple models. It's infra, not domain code, and is exempt from the one-model-per-service rule.
