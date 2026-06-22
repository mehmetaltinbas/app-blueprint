# Design principles

The principles every change is measured against, in Express idiom. The recurring theme: **route handlers stay thin; the real work lives in services**, and dependencies are wired by hand in a composition root.

## 1. Single Responsibility Principle (SRP)

A **controller** (route handler) parses the request, calls a service, and writes the response; a **service** holds business logic; a **repository** owns persistence. Handlers contain no business logic.

## 2. Open-Closed Principle (OCP)

Add behavior with a new strategy registered in the registry array rather than growing a `switch`/`if-else` over an enum.

## 3. Liskov Substitution Principle (LSP)

A dependency typed to an interface works for any implementation without special-casing.

## 4. Interface Segregation Principle (ISP)

Type a collaborator's interface to the minimal methods it actually calls, not one fat service.

## 5. Dependency Inversion Principle (DIP)

Services depend on **interfaces** received through the **constructor**, never a concrete they `new` up or a module they reach for. The composition root binds interfaces to implementations.

## 6. Composition over inheritance

Compose by injecting smaller services/repositories; avoid deep class hierarchies. Share cross-cutting logic via middleware, not base classes.

## 7. Don't Repeat Yourself (DRY)

Move shared logic into middleware, a shared error handler, or utility modules; don't copy validation or mapping across features.

## 8. Separation of Concerns (SoC)

Each feature is its own module; router/controller/service/repository layering keeps transport, business, and persistence concerns distinct.

## 9. Law of Demeter (LoD)

A controller talks to its service; the service talks to its repository. Don't let a controller touch a repository, or reach through a returned object into nested data.

## 10. Keep It Simple, Stupid (KISS)

Prefer plain Express patterns — routers, middleware, `(req, res, next)` — and explicit wiring over a hand-rolled DI container. Keep handlers short and typed.
