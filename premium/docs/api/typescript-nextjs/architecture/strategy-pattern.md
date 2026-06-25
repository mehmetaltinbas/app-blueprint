# Strategy pattern

How the codebase replaces enum-driven `switch` / `if-else` chains with a strategy family per enum. Read this before adding a new value to an existing enum, or introducing a new enum that branches behavior.

## Overview

A strategy family is **Interface + Implementations + Registry + Factory**:

1. **Interface** — a `readonly kind: <Enum>` plus method signatures for value-specific operations.
2. **Implementations** — one class per enum value, implementing the interface.
3. **Registry** — a barrel array listing every implementation in one export.
4. **Factory** — builds a `Map<<Enum>, Strategy>` from the registry and exposes `resolve(kind)`, throwing for an unknown value.

Without a DI container, the registry is the one list you maintain; the factory is a single shared instance imported where needed.

## What strategies can / cannot do

- **Can**: value-specific extraction, validation, formatting, processing; receive collaborators as constructor args.
- **Cannot**: own persistence writes, transactions, or orchestration — the service does that.

## How to apply

```ts
// strategies/<domain>-strategies.registry.ts
export const <domain>Strategies: <Domain>Strategy[] = [
    new Alpha<Domain>Strategy(),
    new Beta<Domain>Strategy(),
];

// strategies/<domain>.factory.ts
export const <domain>Factory = {
    byKind: new Map(<domain>Strategies.map((s) => [s.kind, s])),
    resolve(kind: <Enum>): <Domain>Strategy {
        const s = this.byKind.get(kind);
        if (!s) throw new Error(`No strategy for ${kind}`);
        return s;
    },
};
```

Adding an implementation: create `strategies/implementations/<name>-<domain>.strategy.ts` with `readonly kind = <Enum>.<EnumValue>`, then add it to the registry array. The factory picks it up — no other edit.

### Naming convention

`kind = <Enum>.ALPHA` → class `Alpha<Domain>Strategy`. A mismatched name hides the runtime discriminator from anyone scanning the directory.

### Never write pure pass-through wrappers

A service function that only resolves and delegates with no added logic just duplicates the interface. Call `<domain>Factory.resolve(kind).method(...)` at the call site instead.

## Exceptions

- A service function that resolves a strategy **and** adds logic (validation, persistence, transactions) is a real function, not a wrapper — keep it.
