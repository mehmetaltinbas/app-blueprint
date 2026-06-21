# Strategy pattern

How the codebase replaces enum-driven `match` / `if-else` chains with a strategy family per enum, using Laravel's service container. Read this before adding a new value to an existing enum, or introducing a new enum that branches behavior.

## Overview

A strategy family is **Interface + Implementations + Factory**, in three parts:

1. **Interface** — declares `kind(): <Enum>` plus method signatures for value-specific operations.
2. **Implementations** — one class per enum case, each implementing the interface.
3. **Factory** — resolves the implementations (registered as a **tagged binding** in a `ServiceProvider`) into a map keyed by `kind()`, and exposes `resolve(<Enum>): <Interface>`, throwing for an unknown case.

The container tag means adding an implementation never touches a manual registry — you bind it once in the provider.

## What strategies can do / cannot do

- **Can**: value-specific extraction, validation, formatting, and processing; receive any collaborator via constructor injection.
- **Cannot**: own persistence writes, transactions, or orchestration — the service does that, calling strategy methods at the right points.

## How to apply

### Register implementations as a tag

```php
// <App>ServiceProvider::register()
$this->app->tag(
    [Alpha<Domain>Strategy::class, Beta<Domain>Strategy::class],
    '<domain>.strategies',
);
```

### The factory

```php
class <Domain>StrategyFactory
{
    /** @var array<string, <Domain>Strategy> */
    private array $byKind;

    public function __construct(#[Tagged('<domain>.strategies')] iterable $strategies)
    {
        foreach ($strategies as $s) {
            $this->byKind[$s->kind()->value] = $s;
        }
    }

    public function resolve(<Enum> $kind): <Domain>Strategy
    {
        return $this->byKind[$kind->value]
            ?? throw new InvalidArgumentException("No strategy for {$kind->value}");
    }
}
```

### Adding a new implementation

1. Create `Strategies/<Name><Domain>Strategy.php` implementing the interface, returning its case from `kind()`.
2. Add it to the tag in the `ServiceProvider`.

The factory picks it up via the tag — no other edit.

### Naming convention: class name reflects the `kind`

`kind() === <Enum>::Alpha` → `Alpha<Domain>Strategy`. A mismatched name hides the runtime discriminator from anyone scanning the directory.

### Never write pure pass-through wrappers

A service method that only resolves and delegates with no added logic just duplicates the interface. Inject the factory and call `resolve($kind)->method(...)` at the call site, or expose one `resolve` accessor — not one wrapper per interface method.

## Exceptions

- A service method that resolves a strategy **and** adds logic (validation, persistence, transactions, transformation) is a real method, not a wrapper — keep it.
