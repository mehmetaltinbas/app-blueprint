# Strategy pattern

How the codebase replaces enum-driven `switch` / `if-else` chains with a strategy family per enum. Read this before adding a new value to an existing enum, or before introducing a new enum that branches behavior.

## Overview

A strategy family is **Strategy + Factory + Barrel**, in four parts:

1. **Interface** — defines a `readonly kind` property matching the enum value, plus method signatures for value-specific operations.
2. **Implementations** — `@Injectable()` classes, one per enum value, each implementing the interface.
3. **Barrel** — a `Type<Interface>[]` array that lists all implementations in one export.
4. **Factory** — an `@Injectable()` class implementing `OnModuleInit`. It uses `ModuleRef.get()` to resolve each barrel entry at startup and populates a `Map<<Enum>, Strategy>`. Exposes `resolveStrategy(kind)`, which returns the matching strategy or throws `BadRequestException`.

## What strategies can do

- Value-specific **data extraction** — pull the right fields from a DTO for a given enum value.
- Value-specific **validation** — enforce constraints that apply only to certain values.
- Value-specific **formatting and rendering** — produce different output per value.
- Value-specific **processing** — run value-dependent logic and return results.
- **Inject services** — strategies are NestJS providers, so they can inject any service they need via constructor DI.

## What strategies cannot do

- **Persistence writes** — the service creates, updates, and deletes records.
- **Transactions** — the service manages transaction boundaries and commit/abort.
- **Orchestration** — the service coordinates the overall flow, calling strategy methods at the right points.

Strategies return data or perform isolated operations. They don't own the request lifecycle.

## How to apply

### Adding a new implementation to an existing family

1. Create a file in `strategies/<category>/implementations/<name>.strategy.ts`.
2. Decorate the class with `@Injectable()` and implement the family's interface.
3. Set `readonly kind = <Enum>.<EnumValue>`.
4. Implement all interface methods.
5. Add the class to the barrel array.

The factory auto-registers it via `OnModuleInit`, and the barrel spread in the module's `providers` array registers it as a NestJS provider.

### Adding a new strategy family

1. Create the interface with `readonly kind` + methods in `strategies/<category>/`.
2. Create the factory — copy an existing factory and change the generic types.
3. Create the barrel array.
4. Create implementation classes in `implementations/`.
5. Add `<Category>Factory, ...<Category>StrategiesBarrel` to the module's `providers` array.
6. Inject the factory into the service and call `resolveStrategy()`.

### File naming

```
strategies/<category>/
├── <domain>-<category>-strategy.interface.ts
├── <domain>-<category>.factory.ts
├── <domain>-<category>-strategies.barrel.ts
└── implementations/
    └── <name>-<domain>-<category>.strategy.ts
```

### Naming convention: class name MUST reflect the `kind` value

The discriminator field is named **`kind`** (consistently across every strategy family in the app — not `type`, which collides with the TS keyword and is overloaded with domain object fields like `<model>.type`). Each implementation's class name and file name MUST derive from its `kind` value.

Examples (a `<Enum>` enum branching a `<Domain>` family):

- `kind = <Enum>.ALPHA` → class `Alpha<Domain>Strategy` in `alpha-<domain>.strategy.ts`.
- `kind = <Enum>.BETA` → class `Beta<Domain>Strategy` in `beta-<domain>.strategy.ts`.

A mismatched name (e.g. `Default<Domain>Strategy` whose `kind` is `GAMMA`) silently hides the runtime discriminator from anyone scanning the file tree. Always rename if you change the discriminator.

## Usage patterns

### Internal usage (default)

When the factory is only used within its own service, call it directly inline. No resolver method needed.

```ts
// <module>.service.ts — factory used only within <Module>Service
constructor(private <category>Factory: <Category>Factory) {}

async create(dto: Create<Model>Dto, file?: Express.Multer.File) {
    const strategy = this.<category>Factory.resolveStrategy(dto.type);
    const data = await strategy.extract(dto, file);

    await this.db.<Model>.create({ ...data });
}
```

### External usage (resolver method)

When external modules need strategy access, expose a single `resolveStrategy` method that returns the strategy interface. The caller resolves the strategy and calls methods on it directly.

```ts
// <module>.service.ts — exposes resolver for other modules
resolve<Domain>Strategy(kind: <Enum>): <Domain>Strategy {
    return this.<category>Factory.resolveStrategy(kind);
}

// <other-module>.service.ts — caller resolves and uses the strategy
const strategy = this.<module>Service.resolve<Domain>Strategy(<model>.type);
strategy.evaluate(<model>, input);
strategy.render(<model>, document);
```

### Run-all variant — periodic orchestrators

The standard pattern dispatches **one** strategy per request via `resolveStrategy(kind)`. A small class of consumers — periodic crons that fan out over every implementation on each tick — needs the opposite: run **every** registered strategy in turn, with one failure not stopping the rest.

For these, add a second method on the factory:

```ts
getAllStrategies(): Strategy[] {
    return Array.from(this.strategyMap.values());
}
```

The orchestrator service then iterates and isolates per-strategy errors:

```ts
@Cron(CronExpression.EVERY_WEEK)
async monitorAll(): Promise<void> {
    for (const strategy of this.factory.getAllStrategies()) {
        try {
            await strategy.monitor();
        } catch (error) {
            this.logger.error(`Failed for ${strategy.kind} — others continue`, error);
        }
    }
}
```

Rules that still apply:
- Every strategy still has a `readonly kind` discriminator (used for logging, for the dedup keys it writes, and to keep `resolveStrategy(kind)` working for ad-hoc / test-side single runs).
- `resolveStrategy(kind)` remains the primary method — `getAllStrategies()` is **added**, not a replacement.
- The orchestrator service holds **no** strategy-specific logic; if a branch starts to leak in, that branch belongs inside a strategy.

### Never write pure pass-through wrappers

Do not create service methods that resolve a strategy and delegate to it with no added logic:

```ts
// ❌ pure pass-through wrapper, no added logic
evaluate(<model>: <Model>Document, input: string) {
    const strategy = this.factory.resolveStrategy(<model>.type);
    return strategy.evaluate(<model>, input);
}
```

These wrappers duplicate the strategy interface in the service class and scale O(N) with the number of interface methods. Use a single resolver method instead.

## Exceptions

### Real service methods that resolve strategies

If a method uses the factory **and** adds logic beyond resolving and delegating — validation, persistence writes, transactions, transformation — it is a real service method, not a wrapper. Keep it.

```ts
// ✅ resolves strategy but also manages transactions, writes, orchestration
async create(userId: string, <parent>Id: string, dto: Create<Model>Dto) {
    const strategy = this.<category>Factory.resolveStrategy(dto.type);
    strategy.validateFields(dto);
    const data = strategy.getCreateData(dto);

    await this.db.<Model>.create({ ...commonFields, ...data });
    await this.<parent>Service.register<Model>(userId, <parent>Id, ...);
}
```

### Factory export rule

Never export a factory from a module. Only export the service. The factory is an implementation detail of how strategies are resolved.

```ts
// ✅
@Module({
    providers: [<Module>Service, <Category>Factory, ...<Category>StrategiesBarrel],
    exports: [<Module>Service],
})

// ❌
exports: [<Module>Service, <Category>Factory],
```
