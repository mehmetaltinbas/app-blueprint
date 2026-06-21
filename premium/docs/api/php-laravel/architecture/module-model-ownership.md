# Module-model ownership

How responsibilities for an Eloquent model are scoped to a single feature. Read this when one service needs data from another feature's model. See [data-access.md](data-access.md) for how models are reached.

## Rule

An Eloquent model is **owned by exactly one feature** — the feature whose domain it represents. Only that owner's service queries or writes it. No other service runs Eloquent queries against a foreign model.

| Model      | Owner feature   | Owner service   |
| ---------- | --------------- | --------------- |
| `<ModelA>` | `<feature-a>`   | `<FeatureA>Service` |
| `<ModelB>` | `<feature-b>`   | `<FeatureB>Service` |
| ...        | ...             | ...             |

## Why

- **Invariants stay in one place.** If `<ModelA>->field` ever needs validation or a side effect, the owner service is the single chokepoint; scattered `<ModelA>::where(...)->update(...)` calls would bypass it.
- **Schema changes stay safe.** Renaming a column or relation means updating one service, not grep-hunting every feature that touches the table.
- **Cross-feature calls become explicit.** When `<FeatureB>Service` needs a field off `<ModelA>`, the dependency shows up as `<FeatureA>Service` in the constructor — not a hidden `<ModelA>::find(...)` buried in a helper.

## How to apply

### 1. A service queries only its own model

```php
class <FeatureB>Service
{
    public function __construct(
        private readonly <FeatureA>Service $featureAService,   // owner of <ModelA>
    ) {}
    // queries <ModelB>; never <ModelA>::query()
}
```

### 2. Need data from another model? Inject its service

```php
// ✅ go through the owner
$modelA = $this->featureAService->readById($modelAId);
if ($modelA->field !== null) { ... }

// ❌ <ModelA>::find($modelAId) from a non-owner service
```

### 3. Missing a method on the owner service? Add one there

If `<FeatureB>Service` needs "is this `<ModelA>` active?", add `hasActiveState(int $id): bool` to `<FeatureA>Service` and call it. The owner service exposes the questions other features ask — it doesn't expose the model.

### 4. Mutating a foreign model's field? Add an intent-named method

```php
// <FeatureA>Service
public function setField(int $id, string $field): ResponseBase { ... }

// <FeatureB>Service
$this->featureAService->setField($modelAId, $field);
```

Not a generic `update(int $id, array $attributes)` that lets any caller mass-assign arbitrary fields — name the intent.

## Exceptions

- **Read-only relations you already own.** Traversing an Eloquent relation declared on your own model (`$order->customer`) is a read-through on a record you own, not a foreign query — allowed. See [database-models.md](database-models.md).
- **Infrastructure** (a `cleanDb` test helper, an Artisan migration/seed command) may touch every table. It's infra, not domain code, and is exempt.
