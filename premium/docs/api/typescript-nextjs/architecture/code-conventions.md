# Code conventions

Cross-cutting rules for a Next.js App Router backend.

## Service function return types

### `ResponseBase`

`ResponseBase` is the shared envelope every service function returns — the **one fixed type these docs define**. It lives in `src/shared/types/` and carries nothing domain-specific:

```ts
// src/shared/types/response-base.interface.ts
export default interface ResponseBase {
    isSuccess: boolean;
    message: string;
}
```

- `isSuccess` — whether the operation succeeded; the handler branches on it.
- `message` — a human-readable result; logging and the error boundary read the same field.

### Rule

A service function returns either `ResponseBase` or an interface that **extends** it with the operation's data. The **route handler** maps that envelope to a `NextResponse`.

```ts
// features/<feature>/<feature>.service.ts
export interface Create<Model>Response extends ResponseBase {
    created<Model>: <Model>Dto;
}
export async function create<Model>(input: Create<Model>Input): Promise<Create<Model>Response> {
    const row = await <feature>Repository.create({ ... });
    return { isSuccess: true, message: '<Model> created.', created<Model>: to<Model>Dto(row) };
}

// app/api/<route>/route.ts — thin handler
export async function POST(req: NextRequest) {
    const result = await create<Model>(await req.json());
    return NextResponse.json(result, { status: result.isSuccess ? 201 : 400 });
}
```

## Wiring dependencies — single-instance modules, imported

### Rule

Next.js has **no DI container**, so a shared dependency (DB client, payment provider, cache) is **created once in its own module and imported** where needed. That module is the source of truth — never `new` the client inline in business logic, and never construct two.

```ts
// src/shared/clients/<name>.client.ts — created once
export const <name>Client = create<Name>Client(config.<name>Url);

// service imports the shared instance
import { <name>Client } from '@/shared/clients/<name>.client';
```

### Why

- One instance, one config, one place to swap or fake — the single-source benefit a DI token gives in NestJS, via a module singleton.
- Importing a typed wrapper (not the raw SDK) keeps services testable and provider-agnostic (DIP).

## Imports

### Rule

Absolute `@/` imports only, never deep `../../` (configure `tsconfig` `paths`).

## Exceptions

- A strategy factory's `resolve(...)` returns a strategy interface, not a `ResponseBase` — internal plumbing, not an operation result. See [strategy-pattern.md](strategy-pattern.md).
