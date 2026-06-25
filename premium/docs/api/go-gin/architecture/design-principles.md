# Design principles

The principles every change should be measured against, in Go idiom. SOLID first, then broader guidance for a layered, package-per-feature codebase. The recurring theme: **handlers stay thin; the real work lives in services**, and dependencies are wired by hand in a composition root (`cmd/api/main.go`).

## 1. Single Responsibility Principle (SRP)

Each unit has one reason to change. A **handler** (`*gin.Context` function) parses the request, calls a service, and writes the response; a **service** holds business logic; a **repository** owns persistence. Handlers contain no business logic.

## 2. Open-Closed Principle (OCP)

Open for extension, closed for modification. Add behavior with a new strategy registered in the registry map rather than growing a `switch`/`if-else` over an enum. See [strategy-pattern.md](strategy-pattern.md).

## 3. Liskov Substitution Principle (LSP)

A dependency typed to an interface works for any implementation that satisfies it without special-casing.

## 4. Interface Segregation Principle (ISP)

Type a collaborator's interface to the minimal methods it actually calls, not one fat "everything" service. Go interfaces are implicitly satisfied, so keep them small and define them where they're consumed.

## 5. Dependency Inversion Principle (DIP)

Services depend on **interfaces** (a repository abstraction, a client interface) received through the **constructor**, never on a concrete they build themselves or a package-level singleton they reach for. The composition root binds interfaces to implementations. See [code-conventions.md](code-conventions.md).

## 6. Composition over inheritance

Go has no inheritance — compose behavior by injecting smaller services/repositories into a service, and embed structs only to reuse fields/methods. Share cross-cutting logic via middleware, not a base type.

## 7. Don't Repeat Yourself (DRY)

Move shared logic into middleware, a shared error handler, or utility functions in `internal/shared/`; don't copy validation or mapping across features.

## 8. Separation of Concerns (SoC)

Each feature is its own package (see [project-structure.md](project-structure.md)); the handler/service/repository layering keeps transport, business, and persistence concerns distinct. See [module-model-ownership.md](module-model-ownership.md) for the ownership corollary.

## 9. Law of Demeter (LoD)

A handler talks to its service; the service talks to its repository. Don't reach through a returned struct into nested data, and don't let a handler touch a repository.

## 10. Keep It Simple, Stupid (KISS)

Prefer plain Go and Gin patterns — packages, interfaces, `(T, error)` returns, middleware, `*gin.Context` — and explicit wiring over reflection-based magic or a hand-rolled DI container. Keep handlers short and typed.
