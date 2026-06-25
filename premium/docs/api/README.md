# API docs

Conventions for the backend (`apps/api`), organized as **one module per feature**. The same architecture is expressed for eight backend stacks — pick the one you're building on. The *principles* are shared; the *idioms* are tailored to each stack.

For the frontends see [web-ui](../web-ui/README.md) and [mobile-ui](../mobile-ui/README.md). For the repo-wide layout and cross-app `shared/` module, see the [root README](../../../README.md) and [shared/README.md](../shared/README.md).

## Stacks

- [typescript-nestjs/](typescript-nestjs/README.md) — **TypeScript + NestJS**. DI container, decorators, `ResponseBase`, the `DB_MODELS_SYMBOL` data-access provider, `Symbol` injection tokens; database-agnostic.
- [typescript-expressjs/](typescript-expressjs/README.md) — **TypeScript + Express**. Router/controller/service/repository layering, no DI container (composition-root wiring), thin handlers + error middleware, `ResponseBase`.
- [typescript-nextjs/](typescript-nextjs/README.md) — **TypeScript + Next.js** (App Router). Route handlers / server actions, thin handlers over service functions, single-instance client modules (no DI container), `@/` imports.
- [python-fastapi/](python-fastapi/README.md) — **Python + FastAPI**. Router/service/repository layering, Pydantic schemas, `Depends`-wired dependencies, a `ResponseBase` model, `response_model`.
- [java-spring-boot/](java-spring-boot/README.md) — **Java + Spring Boot**. Constructor injection, `@RestController`/`@Service`/`@Repository` layering, a `ResponseBase` record, Spring Data repositories, `@ConfigurationProperties`.
- [go-gin/](go-gin/README.md) — **Go + Gin**. Packages + interfaces, explicit `(T, error)` returns, handler/service/repository layering, composition-root wiring, an embedded `ResponseBase` struct.
- [csharp-aspnetcore/](csharp-aspnetcore/README.md) — **C# + ASP.NET Core**. `[ApiController]` + services + EF Core repositories, built-in DI, an `IResponseBase` record envelope, the Options pattern.
- [php-laravel/](php-laravel/README.md) — **PHP + Laravel**. Service-container injection, controller/service/Eloquent layering, Form Requests + API Resources, a `ResponseBase` readonly class, tagged-binding strategies.

## What every stack covers

- **Architecture** — design principles, feature-first project structure, module/model ownership, data access, the strategy pattern, public-access pattern, model & code & file conventions, no-hardcoded-values.
- **Testing** — integration-first: the real app against a real database, third-party boundaries stubbed, one spec per endpoint.
