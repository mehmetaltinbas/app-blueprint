# Design principles

The principles every change is measured against, in FastAPI idiom. Recurring theme: **routers stay thin; the real work lives in service classes**, and dependencies arrive through `Depends`.

## 1. Single Responsibility Principle (SRP)

A router path operation validates I/O (via Pydantic) and delegates; it holds no business logic — that's a service. Each module has one reason to change.

## 2. Open-Closed Principle (OCP)

Add behavior with a new strategy registered in the registry rather than growing an `if/elif` chain. Express the contract as a `Protocol` or ABC. See [strategy-pattern.md](strategy-pattern.md).

## 3. Liskov Substitution Principle (LSP)

Any implementation of a `Protocol`/ABC is usable wherever it's expected, with no `isinstance` special-casing.

## 4. Interface Segregation Principle (ISP)

Prefer small, focused `Protocol`s over one fat interface; a function depends only on the methods it calls.

## 5. Dependency Inversion Principle (DIP)

A service depends on **abstractions injected via `Depends`** (a repository protocol, a session), not on concretes it constructs. Path operations receive dependencies as parameters; business logic receives protocol-typed collaborators. See [code-conventions.md](code-conventions.md).

## 6. Composition over inheritance

Compose small functions and inject collaborators. Reserve inheritance for Pydantic model reuse (a response extending `ResponseBase`) and ABCs — not deep service hierarchies.

## 7. Don't Repeat Yourself (DRY)

Shared logic goes in `utils/` or a reusable dependency; recurring validation in a Pydantic validator. Don't copy a query between two services.

## 8. Separation of Concerns (SoC)

Each feature is its own package (see [project-structure.md](project-structure.md)); router/service/repository layering keeps transport, business, and persistence distinct. See [module-model-ownership.md](module-model-ownership.md).

## 9. Law of Demeter (LoD)

A router talks to its service; the service to its repository. Don't reach through a model into nested relationships in a router.

## 10. Keep It Simple, Stupid (KISS)

Prefer idiomatic FastAPI — `Depends`, Pydantic, `response_model` — over bespoke frameworks. Keep functions short and fully type-annotated.
