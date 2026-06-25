# Module-model ownership

How responsibilities for a model are scoped to a single feature. Read this when one service needs data from another feature's model. See [data-access.md](data-access.md) for how repositories are reached.

## Rule

A model (and its repository) is **owned by exactly one feature** — the feature whose domain it represents. Only that owner's service uses the repository. No other service queries a foreign feature's model.

| Model      | Owner feature   | Owner service   |
| ---------- | --------------- | --------------- |
| `<ModelA>` | `<feature-a>`   | `<FeatureA>Service` |
| `<ModelB>` | `<feature-b>`   | `<FeatureB>Service` |
| ...        | ...             | ...             |

## Why

- **Invariants stay in one place.** If `<ModelA>.<field>` ever needs validation or a side effect, the owner service is the single chokepoint; scattered queries would bypass it.
- **Schema changes stay safe.** Renaming a column means updating one service, not grep-hunting every feature.
- **Cross-feature calls become explicit.** When `<FeatureB>Service` needs a field off `<ModelA>`, it depends on `<FeatureA>Service` — not the foreign repository.

## How to apply

### 1. A service depends only on its own repository

```python
class <FeatureB>Service:
    def __init__(self, repository: <FeatureB>Repository, feature_a_service: <FeatureA>Service):
        self._repository = repository
        self._feature_a_service = feature_a_service
```

Never inject `<FeatureA>Repository` into `<FeatureB>Service`.

### 2. Need data from another model? Depend on its service

```python
# ✅ go through the owner
model_a = await self._feature_a_service.read_by_id(model_a_id)

# ❌ query <ModelA> directly from a non-owner service
```

### 3. Missing a method on the owner service? Add one there

If `<FeatureB>Service` needs "is this `<ModelA>` active?", add `has_active_state(id) -> bool` to `<FeatureA>Service`. The owner service exposes the questions other features ask — not the repository.

### 4. Mutating a foreign model's field? Add an intent-named method

```python
# <FeatureA>Service
async def set_<field>(self, id: int, <field>: str) -> ResponseBase: ...
```

Not a generic `update(id, **fields)` that lets any caller mutate arbitrary columns — name the intent.

## Exceptions

- **Read-only relationships you already own** (a SQLAlchemy `relationship` on your own model) are a read-through, not a foreign query — allowed. See [database-models.md](database-models.md).
- **Infrastructure** (a `clean_db` test helper, a migration) may touch every table. It's infra, not domain code, and is exempt.
