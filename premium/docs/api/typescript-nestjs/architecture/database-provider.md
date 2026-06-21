# Database provider

How data models are registered once and injected into services. This is the seam that keeps the codebase **database-agnostic**: services depend on a token, not on a concrete persistence library, so swapping the data layer touches one provider instead of every service.

## Rule

A single provider exposes **every** data model under one injection token, `DB_MODELS_SYMBOL`. A service injects that token and reads **only the model(s) it owns** off it (see [module-model-ownership.md](module-model-ownership.md)).

The token is a **unique `Symbol`**, declared once as a constant and imported everywhere it's used — never a string literal (see [code-conventions.md](code-conventions.md#injection-tokens-are-symbols-declared-once)).

```ts
// src/shared/database/db-models.constant.ts
export const DB_MODELS_SYMBOL = Symbol('DB_MODELS');
```

```ts
// src/shared/database/db-models.provider.ts
export const dbModelsProvider: Provider = {
    provide: DB_MODELS_SYMBOL,
    useFactory: (/* connection / client injected here */) => ({
        <ModelA>: /* data-access object for <ModelA> */,
        <ModelB>: /* data-access object for <ModelB> */,
        // ...one entry per model in the app
    }),
    inject: [/* connection / client token */],
};
```

The value behind each key is a **data-access object** for that model — a repository, a mapper, an ODM/ORM model, or a query-builder handle. Its concrete type is the *only* place the persistence library appears; everything downstream uses the generic shape `db.<Model>.<operation>(...)`.

```ts
// the shape services see — method names are illustrative of your data layer
interface DbModels {
    <Model>: {
        create(data): Promise<<Model>Document>;
        findById(id): Promise<<Model>Document | null>;
        findOne(filter): Promise<<Model>Document | null>;
        find(filter): Promise<<Model>Document[]>;
        update(filter, changes): Promise<<Model>Document | null>;
        delete(filter): Promise<void>;
    };
}
```

## Why

- **One swap point.** The persistence library is named once, in the provider factory. Services never import it, so replacing it (or mocking it) is a single-file change.
- **Ownership is enforceable.** Because a service types its injection as `{ <Model>: ... }` with only its own model, reaching into a foreign model is a type error, not a convention you have to remember (see [module-model-ownership.md](module-model-ownership.md)).
- **Uniform call sites.** Every model is reached the same way — `this.db.<Model>.<operation>(...)` — so a reader doesn't relearn data access per feature.

## How to apply

### A service injects only its own model

```ts
// src/<module>/<module>.service.ts
@Injectable()
export class <Module>Service {
    constructor(
        @Inject(DB_MODELS_SYMBOL) private db: { <Model>: DbModels['<Model>'] },
    ) {}

    async create(...): Promise<Create<Model>Response> {
        const <model> = await this.db.<Model>.create({ ... });
        return { isSuccess: true, message: '<Model> created.', created<Model>: <model> };
    }
}
```

### Adding a new model

1. Implement its data-access object in the persistence layer.
2. Add one entry to the `DB_MODELS_SYMBOL` provider factory: `<Model>: <its data-access object>`.
3. Inject `{ <Model>: ... }` into the owning service. Do not add it to any other service's injected shape.

## Exceptions

- **Infrastructure helpers** that legitimately touch every model — a `cleanDb` routine used by tests, or one-off maintenance/migration scripts — may read the whole models map provided under `DB_MODELS_SYMBOL`. They are infra, not domain code, and are exempt from the one-model-per-service rule.
