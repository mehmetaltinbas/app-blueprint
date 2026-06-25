# API docs

The same architecture, expressed for eight backend stacks. Pick the one you're building on — the *principles* are shared, the *idioms* are tailored to each stack.

## Stacks

- [typescript-nestjs/](typescript-nestjs/README.md) — **TypeScript + NestJS**. Module-per-feature, DI container, decorators, `ResponseBase`, `Symbol` injection tokens.
- [typescript-nextjs/](typescript-nextjs/README.md) — **TypeScript + Next.js** (App Router). Route handlers / server actions, thin handlers over service functions, `@/` imports, single-instance client modules (no DI container).
- [typescript-expressjs/](typescript-expressjs/README.md) — **TypeScript + Express**. Router/controller/service/repository layering, composition-root wiring (no DI container), thin handlers + error middleware.
- [python-fastapi/](python-fastapi/README.md) — **Python + FastAPI**. Routers per feature, Pydantic schemas, `Depends`-based dependency injection, `snake_case`, `response_model`.
- [java-spring-boot/](java-spring-boot/README.md) — **Java + Spring Boot**. `@RestController`/`@Service`/`@Repository` layering, constructor injection, a `ResponseBase` record, Spring Data repositories.
- [go-gin/](go-gin/README.md) — **Go + Gin**. Packages + interfaces, explicit errors, handler/service/repository layering, an embedded `ResponseBase` struct.
- [csharp-aspnetcore/](csharp-aspnetcore/README.md) — **C# + ASP.NET Core**. Controllers/services/EF Core repositories, built-in DI, an `IResponseBase` record envelope.
- [php-laravel/](php-laravel/README.md) — **PHP + Laravel**. Controller/service/Eloquent layering, service-container injection, Form Requests + API Resources, a `ResponseBase` readonly class.

## What every stack covers

- **design-principles** — SOLID + architectural principles, in that stack's idiom.
- **file-conventions** — one artifact per file, dedicated directories per kind, naming.
- **code-conventions** — the response envelope, import discipline, and how dependencies are wired.
