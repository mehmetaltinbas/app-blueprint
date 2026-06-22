# Design principles

The principles every change should be measured against, in Express idiom. SOLID first, then broader guidance for a layered, module-per-feature codebase. The recurring theme: **route handlers stay thin; the real work lives in services**, and dependencies are wired by hand in a composition root.

## 1. Single Responsibility Principle (SRP)

Each unit has one reason to change. A **controller** (route handler) parses the request, calls a service, and writes the response; a **service** holds business logic; a **repository** owns persistence. Handlers contain no business logic.

## 2. Open-Closed Principle (OCP)

Open for extension, closed for modification. Add behavior with a new strategy registered in the barrel rather than growing a `switch`/`if-else` over an enum. See [strategy-pattern.md](strategy-pattern.md).

## 3. Liskov Substitution Principle (LSP)

A dependency typed to an interface works for any implementation without special-casing.

## 4. Interface Segregation Principle (ISP)

Type a collaborator's interface to the minimal methods it actually calls, not one fat "everything" service.

## 5. Dependency Inversion Principle (DIP)

Services depend on **interfaces** (a repository abstraction, a client interface) received through the **constructor**, never on a concrete they `new` up or a module they reach for. The composition root binds interfaces to implementations. See [code-conventions.md](code-conventions.md).

## 6. Composition over inheritance

Compose behavior by injecting smaller services/repositories into a service or a façade; avoid deep class hierarchies. Share cross-cutting logic via middleware, not base classes.

## 7. Don't Repeat Yourself (DRY)

Move shared logic into middleware, a shared error handler, or utility modules; don't copy validation or mapping across features.

## 8. Separation of Concerns (SoC)

Each feature is its own module (see [project-structure.md](project-structure.md)); the router/controller/service/repository layering keeps transport, business, and persistence concerns distinct. See [module-model-ownership.md](module-model-ownership.md) for the ownership corollary.

## 9. Law of Demeter (LoD)

A controller talks to its service; the service talks to its repository. Don't reach through a returned object into nested data, and don't let a controller touch a repository.

## 10. Keep It Simple, Stupid (KISS)

Prefer plain Express patterns — routers, middleware, `(req, res, next)` — and explicit wiring over a bespoke framework or a hand-rolled DI container. Keep handlers short and typed.
