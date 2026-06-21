# Code conventions

Cross-cutting rules for how code is shaped inside `src/`. These apply to every module, regardless of feature.

## Service method return types

### `ResponseBase`

`ResponseBase` is the shared envelope every service response extends — and the **one fixed type these docs define** (everything else in examples is a slot). It lives in `src/shared/types/` and carries nothing domain-specific:

```ts
// src/shared/types/response-base.interface.ts
export default interface ResponseBase {
    isSuccess: boolean;
    message: string;
}
```

- `isSuccess` — whether the operation succeeded. The HTTP layer (and any caller) branches on this without per-method type guards.
- `message` — a human-readable result/failure description. Logging and exception filters read the same field everywhere.

### Rule

Every public service method that performs an operation (create, read, update, delete, etc.) returns either `ResponseBase` itself, or an interface that **extends** it and adds the operation's own data fields.

### Why

- The HTTP layer always knows it can read `isSuccess` and `message` from any service result.
- A consistent envelope makes cross-service composition predictable: callers destructure domain data and don't have to handle each method's bespoke return shape.
- Failure messages have a fixed home, so logging and exception filters see the same field everywhere.

### How to apply

- Define a response interface in `<module>/types/response/` that extends `ResponseBase` and adds the operation's data fields. (`Create<Model>Response` is a slot name — substitute your operation and entity.)
- The service method returns that response type, not the raw record.
- Callers destructure to access domain data.

```ts
// <module>/types/response/create-<model>.response.ts
export interface Create<Model>Response extends ResponseBase {
    created<Model>: <Model>Document; // the operation's own data, on top of isSuccess + message
}

// <module>/<module>.service.ts
async create(...): Promise<Create<Model>Response> {
    const <model> = await this.db.<Model>.create({ ... });
    return { isSuccess: true, message: '<Model> created.', created<Model>: <model> };
}

// caller
const { created<Model> } = await this.<module>Service.create(...);
await this.<module>Service.markReady(created<Model>.id, ...);
```

When a method has no meaningful data to return beyond success/failure, return `ResponseBase` directly:

```ts
async reorder(id: string, order: number): Promise<ResponseBase> {
    await this.db.<Model>.update({ id }, { order });
    return { isSuccess: true, message: '<Model> reordered.' };
}
```

### Exceptions

`resolveStrategy` methods (e.g. `resolve<Model>TypeStrategy`) return a strategy interface, not a `ResponseBase`. They are internal plumbing for strategy resolution, not operation results. See [strategy-pattern.md](strategy-pattern.md) for the broader context.

## Imports

### Rule

Always use absolute imports rooted at `src/`. Never use `./` or `../`.

### Why

- Absolute paths survive file moves: a service can be relocated without rewriting every relative import in its neighbors.
- Search and refactor tools resolve a single canonical path per module instead of branching on relative-depth variants.
- The path itself documents which module a symbol comes from at a glance.

### How to apply

```ts
// ✅
import { <Module>Service } from 'src/<module>/<module>.service';
import ResponseBase from 'src/shared/types/response-base.interface';

// ❌
import { <Module>Service } from './<module>.service';
import ResponseBase from '../../shared/types/response-base.interface';
```

The `tsconfig` `baseUrl` is already configured so absolute paths resolve correctly at build and test time.

## Injection tokens are Symbols, declared once

### Rule

A dependency-injection token is a **unique `Symbol`**, declared once as an exported constant and imported at every provider registration and injection site. Never use a bare string literal as a token, and never retype it. Name the constant `<NAME>_SYMBOL` with the descriptor passed to `Symbol()`:

```ts
export const <NAME>_SYMBOL = Symbol('<NAME>');
```

### Why

- A `Symbol` is **guaranteed unique** — two tokens can never collide even if two modules pick the same descriptive string. String tokens silently collide and resolve to the wrong provider.
- Declaring it once means the provider and every `@Inject` share the same reference; a mistyped *import* fails at compile time, whereas a mistyped string literal fails silently at runtime.
- The constant's declaration is the single source of truth, and the one place to hang a doc comment.

### How to apply

```ts
// src/<module>/constants/<name>.constant.ts
export const FX_RATE_CLIENT_SYMBOL = Symbol('FX_RATE_CLIENT');

// provider registration imports the symbol
{ provide: FX_RATE_CLIENT_SYMBOL, useClass: <FxRateClient> }

// injection imports the same symbol — never a string
constructor(
    @Inject(FX_RATE_CLIENT_SYMBOL) private fxRateClient: <FxRateClient>,
) {}
```

```ts
// ❌ a string-literal token — collision-prone and repeated at every site
@Inject('FX_RATE_CLIENT') private fxRateClient: ...
```

This applies to **every** injection token in the app, including the data-access provider's `DB_MODELS_SYMBOL` (see [database-provider.md](database-provider.md)).
