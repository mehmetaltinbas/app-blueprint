# Code conventions

Cross-cutting rules for how code is shaped. These apply to every feature.

## Service method return types

### `ResponseBase`

`ResponseBase` is the shared envelope every service response implements — the one fixed type these docs define. It lives in the `shared/` package:

```java
// shared/ResponseBase.java
public interface ResponseBase {
    boolean isSuccess();
    String message();
}
```

- `isSuccess()` — whether the operation succeeded; the web layer branches on it without per-method type checks.
- `message()` — a human-readable result; logging and the global `@ControllerAdvice` read the same accessor.

### Rule

Every public service method returns either a `ResponseBase` (for the no-data case) or a record that **implements `ResponseBase`** and adds the operation's data.

```java
public record Create<Model>Response(boolean isSuccess, String message, <Model>Dto created<Model>)
        implements ResponseBase {}

public Create<Model>Response create(...) {
    var saved = repository.save(...);
    return new Create<Model>Response(true, "<Model> created.", toDto(saved));
}
```

## Constructor injection, by type, no field injection

### Rule

Inject dependencies through the **constructor** into `private final` fields — never field or setter injection. Spring resolves beans **by type**; when several beans of one type exist, disambiguate with a **`@Qualifier` whose name is a shared constant**, not a raw string repeated at each site.

```java
@Service
public class <Feature>Service {
    private final <Feature>Repository repository;
    public <Feature>Service(<Feature>Repository repository) { this.repository = repository; }
}
```

### Why

- Constructor injection makes dependencies explicit, supports `final` fields, and allows construction in tests without the Spring context.
- A `@Qualifier` constant is one source of truth; a typo in an imported constant fails at compile time, a typo in a raw string fails at runtime.

## Imports & packages

### Rule

Java imports are already absolute (fully-qualified packages) — there is no relative import to misuse. Keep packages organized by feature; avoid wildcard imports so each symbol's origin is explicit.
