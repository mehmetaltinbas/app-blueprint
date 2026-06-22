# Module-model ownership

How responsibilities for a data model are scoped to a single feature. Read this when one service needs data from another feature's model. See [data-access.md](data-access.md) for how repositories are injected.

## Rule

A data model (and its repository) is **owned by exactly one feature** — the feature whose domain it represents. Only that owner's service holds and uses the repository. No other service injects or queries a foreign feature's repository.

| Model      | Owner feature   | Owner service   |
| ---------- | --------------- | --------------- |
| `<ModelA>` | `<feature-a>`   | `<FeatureA>Service` |
| `<ModelB>` | `<feature-b>`   | `<FeatureB>Service` |
| ...        | ...             | ...             |

## Why

- **Invariants stay in one place.** If `<ModelA>.<field>` ever needs validation or a side effect, the owner service is the single chokepoint; scattered repository writes would bypass it.
- **Schema changes stay safe.** Renaming a field means updating one service, not grep-hunting every feature that touches the model.
- **Cross-feature calls become explicit.** When `<FeatureB>Service` needs a field off `<ModelA>`, the dependency shows up as `<FeatureA>Service` in the constructor — wired in the composition root — not a hidden foreign-repository query.

## How to apply

### 1. A service receives only its own repository

```ts
export class <FeatureB>Service {
    constructor(
        private readonly <featureB>Repository: <FeatureB>Repository, // its own
        private readonly <featureA>Service: <FeatureA>Service,        // owner of <ModelA>
    ) {}
}
```

The composition root never passes `<FeatureA>Repository` to `<FeatureB>Service`.

### 2. Need data from another model? Depend on its service

```ts
// ✅ go through the owner
const { <modelA> } = await this.<featureA>Service.readById(<modelA>Id);
if (<modelA>.<field>) { ... }

// ❌ this.<featureA>Repository.findById(<modelA>Id) from a non-owner service
```

### 3. Missing a method on the owner service? Add one there

If `<FeatureB>Service` needs "is this `<ModelA>` active?", add `hasActiveState(<modelA>Id): Promise<boolean>` to `<FeatureA>Service` and call it. The owner service exposes the questions other features ask — not the repository.

### 4. Mutating a foreign model's field? Add an intent-named method

```ts
// <FeatureA>Service
async set<Field>(id: string, <field>: string): Promise<ResponseBase> { ... }

// <FeatureB>Service
await this.<featureA>Service.set<Field>(<modelA>Id, <field>);
```

Not a generic `update(id, patch)` that lets any caller mutate arbitrary fields — name the intent.

## Exceptions

- **Read-only relations you already own** (an ORM `include`/`populate` of a relation declared on your own model) are a read-through on a record you own, not a foreign query — allowed. See [database-models.md](database-models.md).
- **Infrastructure** (a `cleanDb` test helper, a migration script) may touch every model. It's infra, not domain code, and is exempt.
