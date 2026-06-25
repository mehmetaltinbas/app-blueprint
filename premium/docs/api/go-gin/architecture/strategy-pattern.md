# Strategy pattern

How the codebase replaces enum-driven `switch` / `if-else` chains with a strategy family per enum. Read this before adding a new value to an existing enum, or introducing a new enum that branches behavior.

## Overview

A strategy family is **Interface + Implementations + Registry**, in three parts:

1. **Interface** — declares a `Kind() <Enum>` method plus method signatures for value-specific operations.
2. **Implementations** — one struct per enum value, each satisfying the interface.
3. **Registry** — a `map[<Enum>]<Domain>Strategy` built from the implementations, exposing a `Resolve(kind)` that returns the matching strategy or an error for an unknown value.

Without a DI container, the registry is the single list you maintain; it is constructed once in the composition root and injected where needed.

## What strategies can do / cannot do

- **Can**: value-specific data extraction, validation, formatting, and processing; receive collaborators via the constructor.
- **Cannot**: own persistence writes, transactions, or orchestration — the service does that, calling strategy methods at the right points.

## How to apply

### The registry and resolver

```go
// strategy/registry.go
type <Domain>Registry struct {
    byKind map[<Enum>]<Domain>Strategy
}

func New<Domain>Registry(strategies ...<Domain>Strategy) *<Domain>Registry {
    byKind := make(map[<Enum>]<Domain>Strategy, len(strategies))
    for _, s := range strategies {
        byKind[s.Kind()] = s
    }
    return &<Domain>Registry{byKind: byKind}
}

func (r *<Domain>Registry) Resolve(kind <Enum>) (<Domain>Strategy, error) {
    s, ok := r.byKind[kind]
    if !ok {
        return nil, fmt.Errorf("no strategy for %s", kind)
    }
    return s, nil
}
```

The registry is constructed once in the composition root:

```go
registry := strategy.New<Domain>Registry(
    &Alpha<Domain>Strategy{},
    &Beta<Domain>Strategy{},
)
```

### Adding a new implementation

1. Create `strategy/<name>_strategy.go`, satisfying the interface and returning `<Enum><EnumValue>` from `Kind()`.
2. Add it to the constructor call in the composition root.

The resolver picks it up from the map — no other edit.

### Naming convention: type name reflects the `Kind()`

`Kind() == <Enum>Alpha` → `Alpha<Domain>Strategy`. A mismatched name hides the runtime discriminator from anyone scanning the package.

### Never write pure pass-through wrappers

A service method that only resolves and delegates with no added logic just duplicates the interface. Hold the registry and call `Resolve(kind).Method(...)`, or expose a single `Resolve` accessor — not one wrapper per interface method.

## Exceptions

- A service method that resolves a strategy **and** adds logic (validation, persistence, transactions, transformation) is a real method, not a wrapper — keep it.
