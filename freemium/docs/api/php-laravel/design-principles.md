# Design principles

The principles every change is measured against, in Laravel idiom. SOLID first, then broader guidance for a layered, module-per-feature codebase.

## 1. Single Responsibility Principle (SRP)

Each class has one reason to change. A **controller** maps HTTP and delegates; a **service** holds business logic; an **Eloquent model** represents persistence. Validation lives in a **Form Request**, output shaping in an **API Resource**.

## 2. Open-Closed Principle (OCP)

Open for extension, closed for modification. Add behavior with a new strategy bound in the container rather than growing a `match`/`if-else` over an enum.

## 3. Liskov Substitution Principle (LSP)

A dependency resolved by its interface works for any implementation without `instanceof` special-casing.

## 4. Interface Segregation Principle (ISP)

Prefer small, focused interfaces (a service exposing only the methods a collaborator needs) over one fat contract.

## 5. Dependency Inversion Principle (DIP)

Depend on abstractions (interfaces), not concretes. Type-hint an interface in the constructor and bind it in a `ServiceProvider`; never `new` a collaborator that has dependencies.

## 6. Composition over inheritance

Compose by injecting collaborating services. Use traits for cross-cutting reuse sparingly; reserve inheritance for genuine is-a relationships.

## 7. Don't Repeat Yourself (DRY)

Move shared concerns into middleware, Form Requests, API Resources, query scopes, or shared classes; don't copy validation or mapping across features.

## 8. Separation of Concerns (SoC)

Each feature is its own module/namespace; controller/service/model layering keeps web, business, and persistence concerns distinct.

## 9. Law of Demeter (LoD)

A controller talks to its service; the service talks to its model. Don't query a foreign model from a controller, or reach through a model into nested relations there.

## 10. Keep It Simple, Stupid (KISS)

Prefer idiomatic Laravel — Eloquent relations, Form Requests, API Resources, `config()` — over clever metaprogramming. Keep methods short and typed (`declare(strict_types=1)`).
