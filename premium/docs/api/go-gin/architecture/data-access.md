# Data access

How persistence is reached: a **repository per model behind an interface**, injected into its owner service through the constructor and wired in the composition root. This is the seam that keeps the codebase **database-agnostic** — services depend on a repository interface, not on a driver or ORM scattered through the code.

## Rule

Each model has one **repository** — an interface plus an implementation using your driver/query builder (`sqlx`, `pgx`, `GORM`, …) — owned by its feature's service (see [module-model-ownership.md](module-model-ownership.md)). The service receives the repository **by constructor injection**; it never imports the driver directly, and never touches a foreign feature's repository.

```go
// internal/features/<feature>/repository.go
type <Feature>Repository interface {
    FindById(ctx context.Context, id string) (*<Model>, error)
    FindOwned(ctx context.Context, userId, id string) (*<Model>, error)
    Create(ctx context.Context, data New<Model>) (*<Model>, error)
    Update(ctx context.Context, id string, patch <Model>Patch) (*<Model>, error)
}

// the implementation (sqlx/pgx/GORM/…) is the ONLY place the driver appears
type <feature>Repository struct{ db *sqlx.DB }

func New<Feature>Repository(db *sqlx.DB) <Feature>Repository {
    return &<feature>Repository{db: db}
}
```

```go
// cmd/api/main.go — the driver is named once, here
<feature>Repo := <feature>.New<Feature>Repository(db)
<feature>Svc := <feature>.New<Feature>Service(<feature>Repo /* , ... */)
```

## Why

- **One swap point.** The driver is named only inside repository implementations and the composition root; services are persistence-agnostic and unit-testable with a fake repository.
- **One persistence seam per model.** Query logic for a model lives in its repository; changing how it's fetched touches one file.
- **Constructor injection** makes dependencies explicit and lets tests pass an in-memory repository without a real database.

## How to apply

- Expose intent-named methods on the repository interface (`FindOwned`, `ExistsByEmail`), not a generic `Query(sql string)`.
- Wrap multi-write operations in a transaction inside the service (the repository exposes a transactional unit if needed).
- Return a struct embedding [`ResponseBase`](code-conventions.md#responsebase) from public service methods, not the raw model row.
- Define the repository interface in the feature package that consumes it; the implementation satisfies it implicitly.

## Exceptions

- **Cross-cutting infrastructure** (a `cleanDB` test helper, a migration runner) may touch multiple models/tables directly. It's infra, not domain code, and is exempt from the one-repository-per-service rule.
