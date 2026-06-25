# Design principles

The principles every change is measured against, in Go idiom. The recurring theme: **handlers stay thin; the real work lives in services**, and dependencies are wired by hand in a composition root (`cmd/api/main.go`).

## 1. Single Responsibility Principle (SRP)

A **handler** (`*gin.Context` function) parses the request, calls a service, and writes the response; a **service** holds business logic; a **repository** owns persistence. Handlers contain no business logic.

## 2. Open-Closed Principle (OCP)

Add behavior with a new strategy registered in the registry map rather than growing a `switch`/`if-else` over an enum.

## 3. Liskov Substitution Principle (LSP)

A dependency typed to an interface works for any implementation that satisfies it without special-casing.

## 4. Interface Segregation Principle (ISP)

Type a collaborator's interface to the minimal methods it actually calls, not one fat service. Go interfaces are implicitly satisfied — keep them small and define them where they're consumed.

## 5. Dependency Inversion Principle (DIP)

Services depend on **interfaces** received through the **constructor**, never a concrete they build themselves or a package-level singleton they reach for. The composition root binds interfaces to implementations.

## 6. Composition over inheritance

Go has no inheritance — compose by injecting smaller services/repositories, and embed structs only to reuse fields/methods. Share cross-cutting logic via middleware, not a base type.

## 7. Don't Repeat Yourself (DRY)

Move shared logic into middleware, a shared error handler, or utility functions in `internal/shared/`; don't copy validation or mapping across features.

## 8. Separation of Concerns (SoC)

Each feature is its own package; handler/service/repository layering keeps transport, business, and persistence concerns distinct.

## 9. Law of Demeter (LoD)

A handler talks to its service; the service talks to its repository. Don't let a handler touch a repository, or reach through a returned struct into nested data.

## 10. Keep It Simple, Stupid (KISS)

Prefer plain Go and Gin patterns — packages, interfaces, `(T, error)` returns, middleware, `*gin.Context` — and explicit wiring over reflection-based magic or a hand-rolled DI container. Keep handlers short and typed.
