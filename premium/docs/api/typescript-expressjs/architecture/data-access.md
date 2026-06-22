# Data access

How persistence is reached: a **repository per model behind an interface**, injected into its owner service through the constructor and wired in the composition root. This is the seam that keeps the codebase **database-agnostic** — services depend on a repository interface, not on an ORM or SQL scattered through the code.

## Rule

Each model has one **repository** — an interface plus an implementation using your ORM/query builder — owned by its feature's service (see [module-model-ownership.md](module-model-ownership.md)). The service receives the repository **by constructor injection**; it never imports the ORM directly, and never touches a foreign feature's repository.

```ts
// src/features/<feature>/<feature>.repository.ts
export interface <Feature>Repository {
    findById(id: string): Promise<<Model> | null>;
    findOwned(userId: string, id: string): Promise<<Model> | null>;
    create(data: New<Model>): Promise<<Model>>;
    update(id: string, patch: Partial<<Model>>): Promise<<Model> | null>;
}

// an implementation (Prisma/TypeORM/Knex/…) is the ONLY place the ORM appears
export class <Feature>RepositoryImpl implements <Feature>Repository { /* … */ }
```

```ts
// composition-root.ts — the ORM is named once, here
const <feature>Repository = new <Feature>RepositoryImpl(db);
const <feature>Service = new <Feature>Service(<feature>Repository, ...);
```

## Why

- **One swap point.** The ORM is named only inside repository implementations and the composition root; services are persistence-agnostic and unit-testable with a fake repository.
- **One persistence seam per model.** Query logic for a model lives in its repository; changing how it's fetched touches one file.
- **Constructor injection** makes dependencies explicit and lets tests pass an in-memory repository without a real database.

## How to apply

- Expose intent-named methods on the repository interface (`findOwned`, `existsByEmail`), not a generic `query(sql)`.
- Wrap multi-write operations in a transaction inside the service (the repository exposes a transactional unit if needed).
- Return a [`ResponseBase`](code-conventions.md#responsebase) type from public service methods, not the raw model row.

## Exceptions

- **Cross-cutting infrastructure** (a `cleanDb` test helper, a migration runner) may touch multiple models/tables directly. It's infra, not domain code, and is exempt from the one-repository-per-service rule.
