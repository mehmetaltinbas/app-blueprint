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

- **Invariants stay in one place.** If `<ModelA>.<Field>` ever needs validation or a side effect, the owner service is the single chokepoint; scattered repository writes would bypass it.
- **Schema changes stay safe.** Renaming a field means updating one service, not grep-hunting every feature that touches the model.
- **Cross-feature calls become explicit.** When `<FeatureB>Service` needs a field off `<ModelA>`, the dependency shows up as a `<FeatureA>Service` interface in the constructor — wired in the composition root — not a hidden foreign-repository query.

## How to apply

### 1. A service receives only its own repository

```go
type <FeatureB>Service struct {
    <featureB>Repo <FeatureB>Repository  // its own
    <featureA>Svc  <FeatureA>Service     // owner of <ModelA>
}

func New<FeatureB>Service(repo <FeatureB>Repository, a <FeatureA>Service) *<FeatureB>Service {
    return &<FeatureB>Service{<featureB>Repo: repo, <featureA>Svc: a}
}
```

The composition root never passes a `<FeatureA>Repository` to `New<FeatureB>Service`.

### 2. Need data from another model? Depend on its service

```go
// ✅ go through the owner
res, err := s.<featureA>Svc.ReadById(ctx, <modelA>Id)
if err != nil { return err }
if res.<ModelA>.<Field> { ... }

// ❌ s.<featureA>Repo.FindById(ctx, <modelA>Id) from a non-owner service
```

### 3. Missing a method on the owner service? Add one there

If `<FeatureB>Service` needs "is this `<ModelA>` active?", add `HasActiveState(ctx context.Context, id string) (bool, error)` to `<FeatureA>Service` and call it. The owner service exposes the questions other features ask — not the repository.

### 4. Mutating a foreign model's field? Add an intent-named method

```go
// <FeatureA>Service
func (s *<FeatureA>Service) Set<Field>(ctx context.Context, id, <field> string) (ResponseBase, error) { ... }

// <FeatureB>Service
_, err := s.<featureA>Svc.Set<Field>(ctx, <modelA>Id, <field>)
```

Not a generic `Update(id, patch)` that lets any caller mutate arbitrary fields — name the intent.

## Exceptions

- **Read-only relations you already own** (an ORM preload of a relation declared on your own model) are a read-through on a record you own, not a foreign query — allowed. See [database-models.md](database-models.md).
- **Infrastructure** (a `cleanDB` test helper, a migration script) may touch every model. It's infra, not domain code, and is exempt.
