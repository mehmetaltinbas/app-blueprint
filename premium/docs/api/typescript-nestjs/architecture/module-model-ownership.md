# Module-model ownership

How responsibilities for a data model are scoped to a single module. Read this when one service needs data from another module's model. See [database-provider.md](database-provider.md) for how models are injected in the first place.

## Rule

A data model is **owned by exactly one module** — the module whose domain the model represents. Only that owner's service may read or write it. No other service may pull the foreign model off the `DB_MODELS_SYMBOL` provider and query it directly.

| Model      | Owner module   | Owner service   |
| ---------- | -------------- | --------------- |
| `<ModelA>` | `<ModuleA>`    | `<ModuleA>Service` |
| `<ModelB>` | `<ModuleB>`    | `<ModuleB>Service` |
| `<ModelC>` | `<ModuleC>`    | `<ModuleC>Service` |
| ...        | ...            | ...             |

## Why

- **Invariants stay in one place.** If `<ModelA>.<field>` ever needs validation, logging, or a side effect, the owner service is the single chokepoint. Scattered direct writes across the codebase would bypass it.
- **Schema changes stay safe.** Renaming a field or changing its type means updating one service, not grep-hunting every module that happens to touch the model.
- **Cross-module calls become explicit.** When `<ModuleB>Service` needs a field off `<ModelA>`, the dependency shows up as `<ModuleA>Service` in the constructor — not as a hidden foreign-model query buried inside a private helper.
- **Testability.** Mocking `<ModuleA>Service` stubs an intent (`readById`); mocking `db.<ModelA>.findById` stubs an implementation detail.

## How to apply

### 1. Each service injects only its own model(s)

```ts
// ✅ <ModuleB>Service
constructor(
    @Inject(DB_MODELS_SYMBOL) private db: { <ModelB>: DbModels['<ModelB>'] },
    ...
) {}
```

```ts
// ❌ reaches into foreign models
constructor(
    @Inject(DB_MODELS_SYMBOL) private db: {
        <ModelB>: DbModels['<ModelB>'],
        <ModelA>: DbModels['<ModelA>'],   // foreign
        <ModelC>: DbModels['<ModelC>'],   // foreign
    },
) {}
```

### 2. Need data from another model? Inject its service

```ts
// ✅ go through the owner
const { <modelA> } = await this.<moduleA>Service.readById(<modelA>Id);
if (<modelA>.<field>) { ... }
```

```ts
// ❌
const <modelA> = await this.db.<ModelA>.findById(<modelA>Id);
```

### 3. Missing a method on the owner service? Add one there

If `<ModuleB>Service` needs to know "is this `<ModelA>` in an active state?", add `hasActiveState(<modelA>Id): Promise<boolean>` to `<ModuleA>Service` and call it. Do **not** reach into `db.<ModelA>` from a non-owner service.

The owner service's job is to expose the questions other modules need answered — not to hide the model.

### 4. Mutating a foreign model's field? Add an intent-named setter

When `<ModuleB>Service` needs to persist `<field>` onto a `<ModelA>`, the correct shape is:

```ts
// <ModuleA>Service
async set<Field>(id: string, <field>: string): Promise<ResponseBase> { ... }

// <ModuleB>Service
await this.<moduleA>Service.set<Field>(<modelA>Id, <field>);
```

Not a generic `<moduleA>Service.update(id, { <field> })` — that leaks the field name upward and lets any caller mutate arbitrary `<ModelA>` fields. Name the intent. (Service methods return `ResponseBase`; see [code-conventions.md](code-conventions.md#responsebase).)

### 5. Circular module dependencies — use `forwardRef`

Owner-service calls sometimes cycle: `<ModuleA>Service` needs `<ModuleB>Service`, and `<ModuleB>Service` needs `<ModuleA>Service`. Break the cycle with `forwardRef` in both module imports and constructor injection:

```ts
// <module-a>.module.ts
@Module({
    imports: [forwardRef(() => <ModuleB>Module)],
    ...
})
export class <ModuleA>Module {}

// <module-b>.module.ts
@Module({
    imports: [forwardRef(() => <ModuleA>Module)],
    ...
})
export class <ModuleB>Module {}

// <module-a>.service.ts
constructor(
    ...,
    @Inject(forwardRef(() => <ModuleB>Service)) private <moduleB>Service: <ModuleB>Service,
) {}
```

A cycle is a signal that two modules are tightly coupled — fine when both genuinely need something from each other, but worth asking whether a query can move to a shared-read service before reaching for `forwardRef`.

## Exceptions

### Eager-loading a declared relation

Eager-loading a relation you already own (joining/populating `<relation>` via a reference declared on your own model) technically pulls foreign data, but it's a read-through on a record you own, driven by a relation your model declares. This is allowed — it's how models express relationships. The rule targets writes and ad-hoc cross-model queries, not declared relation loads. See [database-models.md](database-models.md).

### Infrastructure and maintenance code

Test helpers (e.g. a `cleanDb` routine) and one-off maintenance/migration scripts legitimately touch every model. They are infra, not domain code, and are exempt. See [database-provider.md](database-provider.md#exceptions).
