# Code conventions

Cross-cutting rules for a Next.js App Router backend.

## Service functions return a `ResponseBase` envelope

### `ResponseBase`

Every service function returns a consistent envelope — the one fixed type these docs define:

```ts
// src/shared/types/response-base.interface.ts
export default interface ResponseBase {
    isSuccess: boolean;
    message: string;
}
```

### Rule

A service function returns either `ResponseBase` or an interface that **extends** it with the operation's data. The **route handler** maps that envelope to a `NextResponse`.

### How to apply

```ts
// src/features/<feature>/<feature>.service.ts
export interface Create<Model>Response extends ResponseBase {
    created<Model>: <Model>;
}

export async function create<Model>(input: Create<Model>Input): Promise<Create<Model>Response> {
    const <model> = await db.<model>.create({ ... });
    return { isSuccess: true, message: '<Model> created.', created<Model>: <model> };
}

// app/api/<route>/route.ts — thin handler
export async function POST(req: NextRequest) {
    const result = await create<Model>(await req.json());
    return NextResponse.json(result, { status: result.isSuccess ? 201 : 400 });
}
```

## Imports

### Rule

Absolute `@/` imports only, never `../../`.

```ts
import { create<Model> } from '@/features/<feature>/<feature>.service';
```

## Wiring dependencies — one client module, imported

### Rule

Next.js has **no DI container**, so a shared external client (DB, payment provider, cache) is **instantiated once in its own module and imported** wherever needed. That single module is the source of truth — never `new` the client inline in business logic, and never construct two of them.

### Why

- One instance, one config, one place to swap or mock — the same single-source benefit a DI token gives you in NestJS, achieved with a module-level singleton.
- Importing the abstraction (a typed wrapper) rather than the raw SDK keeps service functions testable and provider-agnostic (DIP).

### How to apply

```ts
// src/shared/clients/<name>.client.ts — created once, exported
export const <name>Client = create<Name>Client(env.<NAME>_URL);

// service imports the shared instance, never constructs its own
import { <name>Client } from '@/shared/clients/<name>.client';
```

```ts
// ❌ a new client constructed inside business logic
const client = create<Name>Client(...);   // forks config, can't be mocked
```

