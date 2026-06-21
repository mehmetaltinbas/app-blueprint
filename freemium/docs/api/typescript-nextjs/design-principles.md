# Design principles

The principles every change is measured against, in Next.js (App Router) idiom. The recurring theme: **route handlers and server actions stay thin; the real work lives in plain service functions** you can test and reuse.

## 1. Single Responsibility Principle (SRP)

A route handler, server action, component, or function has one reason to change. A `route.ts` parses input and returns a response; it does **not** contain business logic — that's a service function.

## 2. Open-Closed Principle (OCP)

Add behavior by adding a strategy/handler rather than growing a `switch` in a route handler.

## 3. Liskov Substitution Principle (LSP)

A function typed to an interface works for any implementation of it without special-casing.

## 4. Interface Segregation Principle (ISP)

Type a function's parameters to the minimal shape it uses, not a fat "everything" object.

## 5. Dependency Inversion Principle (DIP)

Service functions depend on **abstractions you pass in or import**, not on concrete clients they construct inline. Without a DI container, you achieve this by importing a single shared client module (see [code-conventions.md](code-conventions.md)) or by passing a dependency as an argument — never by `new`-ing a client inside business logic.

## 6. Composition over inheritance

Compose behavior from small functions and React component composition (and server/client component boundaries). Avoid class hierarchies for services — export functions from a feature's `service` module instead.

## 7. Don't Repeat Yourself (DRY)

Shared logic goes in `lib/`/`src/` utilities or middleware; recurring UI in shared components. Don't copy a validation or fetch between two route handlers — extract it.

## 8. Separation of Concerns (SoC)

Each feature owns its slice: routing under `app/`, logic under `src/features/<feature>/`. Keep server-only code out of client components.

## 9. Law of Demeter (LoD)

A handler talks to its service, not to the service's internals. Don't reach through a returned object into three levels of nested data.

## 10. Keep It Simple, Stupid (KISS)

Prefer the framework's defaults (route handlers, server actions, `fetch`) over bespoke abstractions. Reach for state/data libraries only when plain patterns genuinely fall short.
