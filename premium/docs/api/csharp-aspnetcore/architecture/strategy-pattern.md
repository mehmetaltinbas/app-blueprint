# Strategy pattern

How the codebase replaces enum-driven `switch` / `if-else` chains with a strategy family per enum, using DI collection injection. Read this before adding a new value to an existing enum, or introducing a new enum that branches behavior.

## Overview

A strategy family is **Interface + Implementations + Factory**, in three parts:

1. **Interface** — `I<Domain>Strategy` defines a `Kind` property returning the enum value, plus method signatures for value-specific operations.
2. **Implementations** — one class per enum value, each implementing the interface, registered in `Program.cs`.
3. **Factory** — a class into which the DI container injects **all** implementations as an `IEnumerable<I<Domain>Strategy>`, keyed by `Kind` into a `Dictionary<<Enum>, I<Domain>Strategy>`. It exposes `Resolve(<Enum>)`, returning the matching strategy or throwing for an unknown value.

Collection injection means you never maintain a manual registry — every implementation registered against `I<Domain>Strategy` is wired in automatically.

## What strategies can do / cannot do

- **Can**: value-specific data extraction, validation, formatting, and processing; inject any collaborator they need via the constructor.
- **Cannot**: own persistence writes, transactions, or orchestration — the service does that, calling strategy methods at the right points.

## How to apply

### Adding a new implementation to an existing family

1. Create `Strategies/<Name><Domain>Strategy.cs`, a class implementing the interface.
2. Return the enum value from `Kind`.
3. Implement the methods.
4. Register it: `builder.Services.AddScoped<I<Domain>Strategy, <Name><Domain>Strategy>()`.

That's it — the container injects it into the factory's collection. No registry edit.

### The factory

```csharp
public class <Domain>StrategyFactory
{
    private readonly Dictionary<<Enum>, I<Domain>Strategy> _byKind;

    public <Domain>StrategyFactory(IEnumerable<I<Domain>Strategy> strategies) =>
        _byKind = strategies.ToDictionary(s => s.Kind);

    public I<Domain>Strategy Resolve(<Enum> kind) =>
        _byKind.TryGetValue(kind, out var s)
            ? s
            : throw new ArgumentException($"No strategy for {kind}");
}
```

### Naming convention: class name reflects the `Kind`

Each implementation's class name derives from its `Kind` value: `Kind == <Enum>.Alpha` → `Alpha<Domain>Strategy`. A mismatched name hides the runtime discriminator from anyone scanning the folder.

### Run-all variant — periodic orchestrators

A scheduled job that fans out over **every** implementation each tick iterates the injected `IEnumerable` directly, isolating per-strategy errors so one failure doesn't stop the rest:

```csharp
public async Task RunAllAsync()
{
    foreach (var s in _strategies)
    {
        try { await s.RunAsync(); }
        catch (Exception e) { _logger.LogError(e, "Failed for {Kind} — others continue", s.Kind); }
    }
}
```

### Never write pure pass-through wrappers

A service method that only `Resolve`s and delegates with no added logic just duplicates the interface. Inject the factory and call `Resolve(kind).Method(...)` at the call site, or expose a single `Resolve` accessor — not one wrapper per interface method.

## Exceptions

- A service method that resolves a strategy **and** adds logic (validation, persistence, transactions, transformation) is a real method, not a wrapper — keep it.
