# Data access

How persistence is reached: a **repository per model behind an interface**, backed by **one shared DB client instance**. This keeps the codebase **database-agnostic** — services depend on a repository interface, not on an ORM imported throughout the code.

## Rule

Each model has one **repository** — an interface plus an implementation using your ORM — owned by its feature's service (see [module-model-ownership.md](module-model-ownership.md)). The DB client is created **once** in `src/shared/db.ts` and imported by repositories only; services use the repository, never the ORM directly, and never a foreign feature's repository.

```ts
// src/shared/db.ts — the single client instance, created once
export const db = createClient(config.databaseUrl);

// features/<feature>/<feature>.repository.ts — the ONLY place the ORM appears
export interface <Feature>Repository {
    findById(id: string): Promise<<Model> | null>;
    findOwned(userId: string, id: string): Promise<<Model> | null>;
    create(data: New<Model>): Promise<<Model>>;
    update(id: string, patch: Partial<<Model>>): Promise<<Model> | null>;
}
export const <feature>Repository: <Feature>Repository = { /* uses db */ };
```

## Why

- **One swap point.** The ORM is named only in repository implementations and `db.ts`; services are persistence-agnostic and unit-testable with a fake repository.
- **One client instance.** Creating the client once (not per request/module) avoids connection-pool churn under Next.js's module caching.

## How to apply

- Expose intent-named methods on the repository interface (`findOwned`, `existsByEmail`), not a generic `query(sql)`.
- Wrap multi-write operations in a transaction inside the service.
- Return a [`ResponseBase`](code-conventions.md#responsebase) type from service functions, not the raw row.

## Exceptions

- **Cross-cutting infrastructure** (a `cleanDb` test helper, a migration runner) may touch multiple models directly. It's infra, not domain code, and is exempt.
