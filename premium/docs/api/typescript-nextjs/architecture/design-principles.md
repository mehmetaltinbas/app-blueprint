# Design principles

The principles every change is measured against, in Next.js (App Router) idiom. The recurring theme: **route handlers and server actions stay thin; the real work lives in plain service functions** you can test and reuse.

## 1. Single Responsibility Principle (SRP)

A `route.ts` parses input and returns a response; it holds **no business logic** — that's a service function. A component renders; a hook holds stateful logic.

## 2. Open-Closed Principle (OCP)

Add behavior by adding a strategy to its registry rather than growing a `switch` in a handler. See [strategy-pattern.md](strategy-pattern.md).

## 3. Liskov Substitution Principle (LSP)

A function typed to an interface works for any implementation without special-casing.

## 4. Interface Segregation Principle (ISP)

Type a function's parameters to the minimal shape it uses, not a fat "everything" object.

## 5. Dependency Inversion Principle (DIP)

Service functions depend on **abstractions** — a repository interface, a client interface — that they receive as arguments or import as a single shared module. Without a DI container, you achieve this by importing one shared instance (see [data-access.md](data-access.md)) or passing the dependency in — never by `new`-ing a client inside business logic.

## 6. Composition over inheritance

Compose behavior from small functions and (on the UI side) component composition. Export functions from a feature's service module; avoid class hierarchies for services.

## 7. Don't Repeat Yourself (DRY)

Shared logic goes in `src/shared/` utilities or middleware; recurring UI in shared components. Don't copy validation or a fetch between two route handlers.

## 8. Separation of Concerns (SoC)

Each feature owns its slice: routing under `app/`, logic under `src/features/<feature>/` (see [project-structure.md](project-structure.md)). Keep server-only code out of client components. See [module-model-ownership.md](module-model-ownership.md).

## 9. Law of Demeter (LoD)

A handler talks to its service; the service to its repository. Don't reach through a returned object into nested data, and don't query the DB from a handler.

## 10. Keep It Simple, Stupid (KISS)

Prefer the framework's defaults — route handlers, server actions, `fetch` — over a bespoke DI container or abstraction. Reach for libraries only when plain patterns genuinely fall short.
