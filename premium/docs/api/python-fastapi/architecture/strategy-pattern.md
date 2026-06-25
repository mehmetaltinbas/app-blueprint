# Strategy pattern

How the codebase replaces enum-driven `match` / `if-elif` chains with a strategy family per enum. Read this before adding a new value to an existing enum, or introducing a new enum that branches behavior.

## Overview

A strategy family is **Protocol + Implementations + Registry + Factory**:

1. **Protocol** — declares `kind: <Enum>` plus methods for value-specific operations.
2. **Implementations** — one class per enum value, satisfying the protocol.
3. **Registry** — a dict keyed by `kind`, listing every implementation in one place.
4. **Factory** — a `resolve(kind)` that returns the matching strategy or raises for an unknown value.

## What strategies can / cannot do

- **Can**: value-specific extraction, validation, formatting, processing; receive collaborators in `__init__`.
- **Cannot**: own persistence writes, transactions, or orchestration — the service does that.

## How to apply

```python
# strategies/registry.py
from .alpha import Alpha<Domain>Strategy
from .beta import Beta<Domain>Strategy

_STRATEGIES: dict[<Enum>, <Domain>Strategy] = {
    s.kind: s for s in (Alpha<Domain>Strategy(), Beta<Domain>Strategy())
}

def resolve(kind: <Enum>) -> <Domain>Strategy:
    try:
        return _STRATEGIES[kind]
    except KeyError:
        raise ValueError(f"No strategy for {kind}")
```

Adding an implementation: create `strategies/<name>.py` with `kind = <Enum>.<EnumValue>`, then add it to the registry tuple. `resolve` picks it up — no other edit.

### Naming convention

`kind == <Enum>.ALPHA` → class `Alpha<Domain>Strategy`. A mismatched name hides the runtime discriminator from anyone scanning the package.

### Never write pure pass-through wrappers

A service method that only resolves and delegates with no added logic just duplicates the protocol. Call `resolve(kind).method(...)` at the call site instead.

## Exceptions

- A service method that resolves a strategy **and** adds logic (validation, persistence, transactions) is a real method, not a wrapper — keep it.
