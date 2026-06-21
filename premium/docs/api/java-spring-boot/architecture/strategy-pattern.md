# Strategy pattern

How the codebase replaces enum-driven `switch` / `if-else` chains with a strategy family per enum, using Spring's auto-wiring. Read this before adding a new value to an existing enum, or introducing a new enum that branches behavior.

## Overview

A strategy family is **Interface + Implementations (beans) + Factory**, in three parts:

1. **Interface** — defines a `kind()` returning the enum value, plus method signatures for value-specific operations.
2. **Implementations** — one `@Component` per enum value, each implementing the interface.
3. **Factory** — a `@Component` into which Spring auto-wires **all** implementations (as a `List` or `Map`), keyed by `kind()` into a `Map<<Enum>, Strategy>`. It exposes `resolve(<Enum>)`, returning the matching strategy or throwing for an unknown value.

Spring's collection injection means you never maintain a manual registry — every bean implementing the interface is wired in automatically.

## What strategies can do / cannot do

- **Can**: value-specific data extraction, validation, formatting, and processing; inject any collaborator they need via the constructor.
- **Cannot**: own persistence writes, transactions, or orchestration — the `@Service` does that, calling strategy methods at the right points.

## How to apply

### Adding a new implementation to an existing family

1. Create `strategy/<Name><Domain>Strategy.java`, a `@Component` implementing the interface.
2. Return the enum value from `kind()`.
3. Implement the methods.

That's it — Spring auto-wires it into the factory's collection on startup. No registry edit.

### The factory

```java
@Component
public class <Domain>StrategyFactory {
    private final Map<<Enum>, <Domain>Strategy> byKind;

    public <Domain>StrategyFactory(List<<Domain>Strategy> strategies) {
        this.byKind = strategies.stream()
            .collect(Collectors.toMap(<Domain>Strategy::kind, identity()));
    }

    public <Domain>Strategy resolve(<Enum> kind) {
        var s = byKind.get(kind);
        if (s == null) throw new IllegalArgumentException("No strategy for " + kind);
        return s;
    }
}
```

### Naming convention: class name reflects the `kind`

Each implementation's class name derives from its `kind` value: `kind() == <Enum>.ALPHA` → `Alpha<Domain>Strategy`. A mismatched name hides the runtime discriminator from anyone scanning the package.

### Run-all variant — periodic orchestrators

A scheduled job that fans out over **every** implementation each tick iterates the injected `List` directly, isolating per-strategy errors so one failure doesn't stop the rest:

```java
@Scheduled(cron = "...")
public void runAll() {
    for (var s : strategies) {
        try { s.run(); } catch (Exception e) { log.error("Failed for {} — others continue", s.kind(), e); }
    }
}
```

### Never write pure pass-through wrappers

A service method that only `resolve`s and delegates with no added logic just duplicates the interface. Inject the factory and call `resolve(kind).method(...)` at the call site, or expose a single `resolve` accessor — not one wrapper per interface method.

## Exceptions

- A service method that resolves a strategy **and** adds logic (validation, persistence, transactions, transformation) is a real method, not a wrapper — keep it.
