# Code conventions

Cross-cutting rules for how code is shaped. These apply to every feature.

## Service method return types

### `ResponseBase`

`ResponseBase` is the shared envelope every service response implements — the **one fixed type these docs define**. It lives in the `shared/` package and carries nothing domain-specific:

```java
// shared/ResponseBase.java
public interface ResponseBase {
    boolean isSuccess();
    String message();
}
```

- `isSuccess()` — whether the operation succeeded; the web layer branches on it without per-method type checks.
- `message()` — a human-readable result; logging and the global `@ControllerAdvice` read the same accessor everywhere.

### Rule

Every public service method that performs an operation returns either a `ResponseBase` (a small record implementing it for the no-data case) or a record that **implements `ResponseBase`** and adds the operation's data.

```java
// <feature>/dto/Create<Model>Response.java
public record Create<Model>Response(boolean isSuccess, String message, <Model>Dto created<Model>)
        implements ResponseBase {}

// <feature>/<Feature>Service.java
public Create<Model>Response create(...) {
    var saved = repository.save(...);
    return new Create<Model>Response(true, "<Model> created.", toDto(saved));
}
```

### Why

- The web layer always finds `isSuccess()`/`message()` on any service result.
- A consistent envelope makes cross-service composition predictable; callers read domain data off a known shape.

## Constructor injection, by type, no field injection

### Rule

Inject dependencies through the **constructor** into `private final` fields — never field injection (`@Autowired` on a field) or setter injection. Spring resolves beans **by type**; when several beans of one type exist, disambiguate with a **`@Qualifier` whose name is a shared constant**, not a raw string repeated at each site.

```java
@Service
public class <Feature>Service {
    private final <Feature>Repository repository;
    public <Feature>Service(<Feature>Repository repository) { this.repository = repository; }
}

// when two beans of one type exist:
public PaymentService(@Qualifier(BeanNames.STRIPE_CLIENT) PaymentClient client) { ... }
```

### Why

- Constructor injection makes dependencies explicit and supports `final` (immutable) fields and construction in tests without the Spring context.
- A `@Qualifier` constant (`BeanNames.STRIPE_CLIENT`) is one source of truth; a typo in an imported constant fails at compile time, a typo in a raw string fails at runtime.

## Imports & packages

### Rule

Java imports are already absolute (fully-qualified packages) — there is no relative import to misuse. Keep packages organized by feature (see [project-structure.md](project-structure.md)); avoid wildcard imports so each symbol's origin is explicit.

## Exceptions

- A strategy factory's `resolve(...)` returns a strategy interface, not a `ResponseBase` — it's internal plumbing, not an operation result. See [strategy-pattern.md](strategy-pattern.md).
