# Data access

How persistence is reached: **EF Core repositories behind interfaces**, injected by type through the constructor. This is the seam that keeps persistence out of business logic — services depend on a repository interface, not on `DbContext` or LINQ scattered through the code.

## Rule

Each entity has one **repository** — an `I<Feature>Repository` interface with an EF Core implementation — owned by its feature's service (see [module-model-ownership.md](module-model-ownership.md)). The service injects that repository **by its interface via the constructor**; it never field-injects, never `new`s it, and never reaches a foreign feature's repository. The `DbContext` is used **only inside repository implementations**.

```csharp
// Features/<Feature>/I<Feature>Repository.cs
public interface I<Feature>Repository
{
    Task<<Model>?> FindByIdAndUserIdAsync(long id, long userId);
}

// Features/<Feature>/<Feature>Repository.cs
public class <Feature>Repository : I<Feature>Repository
{
    private readonly AppDbContext _db;
    public <Feature>Repository(AppDbContext db) => _db = db;

    public Task<<Model>?> FindByIdAndUserIdAsync(long id, long userId) =>
        _db.<Model>s.FirstOrDefaultAsync(x => x.Id == id && x.UserId == userId);
}

// Features/<Feature>/<Feature>Service.cs
public class <Feature>Service : I<Feature>Service
{
    private readonly I<Feature>Repository _repository;
    public <Feature>Service(I<Feature>Repository repository) => _repository = repository;
}
```

Register both in `Program.cs`: `builder.Services.AddScoped<I<Feature>Repository, <Feature>Repository>()`.

## Why

- **One persistence seam per entity.** The repository is the only place EF Core queries for that entity live; swapping the query (or the store) touches one file.
- **Ownership is enforceable.** A foreign feature has no `I<Feature>Repository` in scope — it depends on `I<Feature>Service` instead.
- **Constructor injection** makes dependencies explicit, supports `readonly` fields, and allows construction in tests without the DI container.

## How to apply

- Keep EF Core LINQ (`_db.<Model>s.Where(...)`, `Include(...)`) **inside repository implementations**; services call repository methods, not `DbContext`.
- Use `async`/`await` and `Task<T>` end to end; a service method wraps a write in a transaction (`DbContext.SaveChangesAsync`, or an explicit transaction) at the service layer, not the controller or repository.
- Return domain results as an [`IResponseBase`](code-conventions.md#responsebase) type, not the raw entity, from public service methods.

## Exceptions

- **Cross-cutting infrastructure** (a `CleanDb` test helper, a batch/migration job) may touch multiple entities through the `DbContext`. It's infra, not domain code, and is exempt from the one-repository-per-service rule.
