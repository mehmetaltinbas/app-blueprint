# Code conventions

Cross-cutting rules for how code is shaped inside `src/`. These apply to every feature.

## Service method return types

### `ResponseBase`

`ResponseBase` is the shared envelope every service response extends — the **one fixed type these docs define**. It lives in `src/shared/types/` and carries nothing domain-specific:

```ts
// src/shared/types/response-base.interface.ts
export default interface ResponseBase {
    isSuccess: boolean;
    message: string;
}
```

- `isSuccess` — whether the operation succeeded; the controller branches on it without per-method type guards.
- `message` — a human-readable result; logging and the error middleware read the same field everywhere.

### Rule

Every public service method returns either `ResponseBase` or an interface that **extends** it and adds the operation's data fields.

```ts
export interface Create<Model>Response extends ResponseBase {
    created<Model>: <Model>Dto;
}

async create(...): Promise<Create<Model>Response> {
    const <model> = await this.<feature>Repository.create({ ... });
    return { isSuccess: true, message: '<Model> created.', created<Model>: to<Model>Dto(<model>) };
}
```

## Thin controllers + centralized error middleware

### Rule

A controller handler parses/validates input, calls one service method, maps the `ResponseBase` to a status + JSON, and returns. Errors are not handled per-handler: throw (or `next(err)`) and let a **single error-handling middleware** translate errors to responses.

```ts
export const create<Model> = async (req: Request, res: Response, next: NextFunction) => {
    try {
        const result = await <feature>Service.create(req.body);
        res.status(result.isSuccess ? 201 : 400).json(result);
    } catch (err) { next(err); }
};
```

## Dependency injection via the composition root

### Rule

Wire dependencies by **constructor injection**, assembled in one **composition root** (`composition-root.ts`). Services and repositories declare their dependencies as constructor parameters typed to **interfaces**; nothing constructs its own collaborators or imports a singleton client inside business logic.

### Why

- The composition root is the Express stand-in for a DI container: one place to see and swap every binding, and to inject fakes in tests.
- Interface-typed constructor params keep services persistence- and provider-agnostic (DIP).

## Imports

### Rule

Use absolute imports rooted at `src/` (configure `tsconfig` `baseUrl`/`paths`); never deep `../../`.

```ts
import ResponseBase from 'src/shared/types/response-base.interface';
```

## Exceptions

- A strategy factory's `resolve(...)` returns a strategy interface, not a `ResponseBase` — internal plumbing, not an operation result. See [strategy-pattern.md](strategy-pattern.md).
