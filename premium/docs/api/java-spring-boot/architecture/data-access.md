# Data access

How persistence is reached: **Spring Data repositories**, injected by type through the constructor. This is the seam that keeps persistence out of business logic — services depend on a repository interface, not on `EntityManager` or SQL scattered through the code.

## Rule

Each entity has one **`@Repository`** — a Spring Data interface — owned by its feature's service (see [module-model-ownership.md](module-model-ownership.md)). The service injects that repository **by type via the constructor**; it never uses field injection and never reaches a foreign feature's repository.

```java
// <feature>/<Feature>Repository.java
public interface <Feature>Repository extends JpaRepository<<Model>, Long> {
    Optional<<Model>> findByIdAndUserId(Long id, Long userId);   // derived query
}

// <feature>/<Feature>Service.java
@Service
public class <Feature>Service {
    private final <Feature>Repository repository;

    public <Feature>Service(<Feature>Repository repository) {   // constructor injection
        this.repository = repository;
    }
}
```

## Why

- **One persistence seam per entity.** The repository interface is the only place queries for that entity live; swapping the query (or the store) touches one file.
- **Ownership is enforceable.** Keep the repository package-private so only its feature can inject it — the compiler stops a foreign feature from reaching in.
- **Constructor injection** makes dependencies explicit, supports `final` fields, and allows construction in tests without the Spring context.

## How to apply

- Prefer Spring Data **derived queries** (`findByUserId`, `existsByEmail`) and `@Query` for the rest; avoid hand-rolled `EntityManager` use in services.
- A service method wraps a write in a transaction with `@Transactional` (on the service, not the controller or repository).
- Return domain results as a [`ResponseBase`](code-conventions.md#responsebase) type, not the raw entity, from public service methods.

## Exceptions

- **Cross-cutting infrastructure** (a `cleanDb` test helper, a batch/migration job) may touch multiple repositories. It's infra, not domain code, and is exempt from the one-repository-per-service rule.
