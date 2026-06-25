# Module-model ownership

How responsibilities for an entity are scoped to a single feature. Read this when one service needs data from another feature's entity. See [data-access.md](data-access.md) for how repositories are injected.

## Rule

An entity (and its repository) is **owned by exactly one feature** — the feature whose domain it represents. Only that owner's service injects and uses the repository. No other service injects a foreign feature's repository.

| Entity     | Owner feature   | Owner service       |
| ---------- | --------------- | ------------------- |
| `<ModelA>` | `<feature-a>`   | `<FeatureA>Service` |
| `<ModelB>` | `<feature-b>`   | `<FeatureB>Service` |
| ...        | ...             | ...                 |

## Why

- **Invariants stay in one place.** If `<ModelA>.<Field>` ever needs validation or a side effect, the owner service is the single chokepoint; scattered repository writes would bypass it.
- **Schema changes stay safe.** Renaming a column or navigation property means updating one service, not grep-hunting every feature that touches the table.
- **Cross-feature calls become explicit.** When `<FeatureB>Service` needs a field off `<ModelA>`, the dependency shows up as `I<FeatureA>Service` in the constructor — not a hidden foreign-repository query.
- **Interface-only exposure** keeps this enforceable: other features depend on `I<FeatureA>Service`, never on `I<FeatureA>Repository`, which is registered only for its owner's use.

## How to apply

### 1. A service injects only its own repository

```csharp
public class <FeatureB>Service : I<FeatureB>Service
{
    private readonly I<FeatureB>Repository _repository;        // its own
    private readonly I<FeatureA>Service _featureAService;      // owner of <ModelA>

    public <FeatureB>Service(I<FeatureB>Repository repository, I<FeatureA>Service featureAService)
    {
        _repository = repository;
        _featureAService = featureAService;
    }
}
```

Do **not** inject `I<FeatureA>Repository` into `<FeatureB>Service`.

### 2. Need data from another entity? Inject its service

```csharp
// ✅ go through the owner
var modelA = await _featureAService.ReadByIdAsync(modelAId);
if (modelA.Field is not null) { ... }

// ❌ inject and query the foreign repository directly
```

### 3. Missing a method on the owner service? Add one there

If `<FeatureB>Service` needs "is this `<ModelA>` active?", add `Task<bool> HasActiveStateAsync(long id)` to `I<FeatureA>Service` and call it. The owner service exposes the questions other features ask — it doesn't expose the repository.

### 4. Mutating a foreign entity's field? Add an intent-named method

```csharp
// I<FeatureA>Service
Task<IResponseBase> SetFieldAsync(long id, string field);

// <FeatureB>Service
await _featureAService.SetFieldAsync(modelAId, field);
```

Not a generic `UpdateAsync(id, entity)` that lets any caller mutate arbitrary fields — name the intent.

## Exceptions

- **Read-only navigation you already own.** Traversing a navigation property declared on your own entity (`order.Customer`) is a read-through on a record you own, not a foreign query — allowed. See [database-models.md](database-models.md).
- **Infrastructure** (a `CleanDb` test helper, a one-off migration runner) may touch every table. It's infra, not domain code, and is exempt.
