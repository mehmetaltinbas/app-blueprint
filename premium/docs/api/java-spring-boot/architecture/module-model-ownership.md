# Module-model ownership

How responsibilities for an entity are scoped to a single feature. Read this when one service needs data from another feature's entity. See [data-access.md](data-access.md) for how repositories are injected.

## Rule

An entity (and its `@Repository`) is **owned by exactly one feature** — the feature whose domain it represents. Only that owner's service injects and uses the repository. No other service injects a foreign feature's repository.

| Entity     | Owner feature   | Owner service   |
| ---------- | --------------- | --------------- |
| `<ModelA>` | `<feature-a>`   | `<FeatureA>Service` |
| `<ModelB>` | `<feature-b>`   | `<FeatureB>Service` |
| ...        | ...             | ...             |

## Why

- **Invariants stay in one place.** If `<ModelA>.<field>` ever needs validation or a side effect, the owner service is the single chokepoint; scattered repository writes would bypass it.
- **Schema changes stay safe.** Renaming a column or association means updating one service, not grep-hunting every feature that touches the table.
- **Cross-feature calls become explicit.** When `<FeatureB>Service` needs a field off `<ModelA>`, the dependency shows up as `<FeatureA>Service` in the constructor — not a hidden foreign-repository query.
- **Package-private repositories** let the compiler enforce this: keep `<FeatureA>Repository` package-private so only its feature can inject it.

## How to apply

### 1. A service injects only its own repository

```java
@Service
public class <FeatureB>Service {
    private final <FeatureB>Repository repository;          // its own
    private final <FeatureA>Service featureAService;        // owner of <ModelA>

    public <FeatureB>Service(<FeatureB>Repository repository, <FeatureA>Service featureAService) {
        this.repository = repository;
        this.featureAService = featureAService;
    }
}
```

Do **not** inject `<FeatureA>Repository` into `<FeatureB>Service`.

### 2. Need data from another entity? Inject its service

```java
// ✅ go through the owner
var modelA = featureAService.readById(modelAId);
if (modelA.getField() != null) { ... }

// ❌ inject and query the foreign repository directly
```

### 3. Missing a method on the owner service? Add one there

If `<FeatureB>Service` needs "is this `<ModelA>` active?", add `boolean hasActiveState(Long id)` to `<FeatureA>Service` and call it. The owner service exposes the questions other features ask — it doesn't expose the repository.

### 4. Mutating a foreign entity's field? Add an intent-named method

```java
// <FeatureA>Service
public ResponseBase setField(Long id, String field) { ... }

// <FeatureB>Service
featureAService.setField(modelAId, field);
```

Not a generic `update(id, entity)` that lets any caller mutate arbitrary fields — name the intent.

## Exceptions

- **Read-only associations you already own.** Traversing a JPA association declared on your own entity (`order.getCustomer()`) is a read-through on a record you own, not a foreign query — allowed. See [database-models.md](database-models.md).
- **Infrastructure** (a `cleanDb` test helper, a one-off migration runner) may touch every table. It's infra, not domain code, and is exempt.
