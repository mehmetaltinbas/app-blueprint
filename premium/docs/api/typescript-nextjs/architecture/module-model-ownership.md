# Module-model ownership

How responsibilities for a data model are scoped to a single feature. Read this when one service needs data from another feature's model. See [data-access.md](data-access.md) for how repositories are reached.

## Rule

A data model (and its repository) is **owned by exactly one feature** — the feature whose domain it represents. Only that owner's service imports and uses the repository. No other service queries a foreign feature's model.

| Model      | Owner feature   | Owner service   |
| ---------- | --------------- | --------------- |
| `<ModelA>` | `<feature-a>`   | `<featureA>.service.ts` |
| `<ModelB>` | `<feature-b>`   | `<featureB>.service.ts` |
| ...        | ...             | ...             |

## Why

- **Invariants stay in one place.** If `<ModelA>.<field>` ever needs validation or a side effect, the owner service is the single chokepoint; scattered repository writes would bypass it.
- **Schema changes stay safe.** Renaming a field means updating one service, not grep-hunting every feature that touches the model.
- **Cross-feature calls become explicit.** When `<featureB>` needs a field off `<ModelA>`, it imports `<featureA>`'s service — not the foreign repository.

## How to apply

### 1. A service imports only its own repository

```ts
// features/<feature-b>/<feature-b>.service.ts
import { <featureB>Repository } from '@/features/<feature-b>/<feature-b>.repository';
import * as <featureA>Service from '@/features/<feature-a>/<feature-a>.service';   // owner of <ModelA>
```

Never import `<featureA>`'s repository into `<feature-b>`.

### 2. Need data from another model? Call its service

```ts
// ✅ go through the owner
const { <modelA> } = await <featureA>Service.readById(<modelA>Id);

// ❌ <featureA>Repository.findById(...) from a non-owner feature
```

### 3. Missing a function on the owner service? Add one there

If `<feature-b>` needs "is this `<ModelA>` active?", add `hasActiveState(id)` to `<feature-a>`'s service and call it. The owner service exposes the questions other features ask — not the repository.

### 4. Mutating a foreign model's field? Add an intent-named function

```ts
// <feature-a> service
export async function set<Field>(id: string, <field>: string): Promise<ResponseBase> { ... }
```

Not a generic `update(id, patch)` that lets any caller mutate arbitrary fields — name the intent.

## Exceptions

- **Read-only relations you already own** (an ORM `include` of a relation on your own model) are a read-through, not a foreign query — allowed. See [database-models.md](database-models.md).
- **Infrastructure** (a `cleanDb` test helper, a migration script) may touch every model. It's infra, not domain code, and is exempt.
