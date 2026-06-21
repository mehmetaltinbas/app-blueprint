# Code conventions

Cross-cutting rules for how code is shaped inside `src/`. These apply to every module.

## Service method return types

### `ResponseBase`

`ResponseBase` is the shared envelope every service response extends — the one fixed type these docs define:

```ts
// src/shared/types/response-base.interface.ts
export default interface ResponseBase {
    isSuccess: boolean;
    message: string;
}
```

- `isSuccess` — the HTTP layer branches on this without per-method type guards.
- `message` — a human-readable result; logging and exception filters read the same field everywhere.

### Rule

Every public service method that performs an operation returns either `ResponseBase` itself, or an interface that **extends** it and adds the operation's data fields.

### How to apply

```ts
// <module>/types/response/create-<model>.response.ts
export interface Create<Model>Response extends ResponseBase {
    created<Model>: <Model>Document;
}

// <module>/<module>.service.ts
async create(...): Promise<Create<Model>Response> {
    const <model> = await this.db.<Model>.create({ ... });
    return { isSuccess: true, message: '<Model> created.', created<Model>: <model> };
}
```

When there's no data beyond success/failure, return `ResponseBase` directly.

## Imports

### Rule

Always use absolute imports rooted at `src/`. Never `./` or `../`.

```ts
// ✅
import { <Module>Service } from 'src/<module>/<module>.service';
// ❌
import { <Module>Service } from './<module>.service';
```

The `tsconfig` `baseUrl` is configured so absolute paths resolve at build and test time.

## Injection tokens are Symbols, declared once

### Rule

A dependency-injection token is a **unique `Symbol`**, declared once as an exported constant and imported at every provider registration and injection site. Never a bare string literal.

```ts
export const <NAME>_SYMBOL = Symbol('<NAME>');
```

### Why

- A `Symbol` is guaranteed unique — string tokens silently collide and resolve to the wrong provider.
- One declaration means a mistyped *import* fails at compile time; a mistyped string fails silently at runtime.

### How to apply

```ts
// src/<module>/constants/<name>.constant.ts
export const FX_RATE_CLIENT_SYMBOL = Symbol('FX_RATE_CLIENT');

// provider + injection both import the symbol
{ provide: FX_RATE_CLIENT_SYMBOL, useClass: <FxRateClient> }
constructor(@Inject(FX_RATE_CLIENT_SYMBOL) private fxRateClient: <FxRateClient>) {}
```

This applies to every injection token, including the data-access provider's `DB_MODELS_SYMBOL`.
