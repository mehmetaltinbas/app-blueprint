# Strategy pattern

How the codebase replaces enum-driven `switch` / `if-else` chains with a strategy family per enum. Read this before adding a new value to an existing enum, or introducing a new enum that branches behavior.

## Overview

A strategy family is **Interface + Implementations + Registry + Factory**, in four parts:

1. **Interface** — declares a `readonly kind: <Enum>` plus method signatures for value-specific operations.
2. **Implementations** — one class per enum value, each implementing the interface.
3. **Registry** — a barrel array listing every implementation in one export.
4. **Factory** — builds a `Map<<Enum>, Strategy>` from the registry and exposes `resolve(kind)`, returning the matching strategy or throwing for an unknown value.

Without a DI container, the registry is the single list you maintain; the factory and the registry are constructed once in the composition root and injected where needed.

## What strategies can do / cannot do

- **Can**: value-specific data extraction, validation, formatting, and processing; receive collaborators via the constructor.
- **Cannot**: own persistence writes, transactions, or orchestration — the service does that, calling strategy methods at the right points.

## How to apply

### The registry and factory

```ts
// strategies/<domain>-strategies.registry.ts
export const <domain>Strategies: <Domain>Strategy[] = [
    new Alpha<Domain>Strategy(),
    new Beta<Domain>Strategy(),
];

// strategies/<domain>.factory.ts
export class <Domain>Factory {
    private readonly byKind = new Map<<Enum>, <Domain>Strategy>(
        <domain>Strategies.map((s) => [s.kind, s]),
    );
    resolve(kind: <Enum>): <Domain>Strategy {
        const s = this.byKind.get(kind);
        if (!s) throw new Error(`No strategy for ${kind}`);
        return s;
    }
}
```

### Adding a new implementation

1. Create `strategies/implementations/<name>-<domain>.strategy.ts`, implementing the interface and setting `readonly kind = <Enum>.<EnumValue>`.
2. Add it to the registry array.

The factory picks it up from the registry — no other edit.

### Naming convention: class name reflects the `kind`

`kind = <Enum>.ALPHA` → `Alpha<Domain>Strategy`. A mismatched name hides the runtime discriminator from anyone scanning the directory.

### Never write pure pass-through wrappers

A service method that only resolves and delegates with no added logic just duplicates the interface. Inject the factory and call `resolve(kind).method(...)`, or expose a single `resolve` accessor — not one wrapper per interface method.

## Exceptions

- A service method that resolves a strategy **and** adds logic (validation, persistence, transactions, transformation) is a real method, not a wrapper — keep it.
