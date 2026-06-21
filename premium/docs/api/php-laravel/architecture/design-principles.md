# Design principles

The principles every change should be measured against, in Laravel idiom. SOLID first, then broader guidance for a layered, module-per-feature codebase. When a design decision is contentious, point at the principle that resolves it.

## 1. Single Responsibility Principle (SRP)

Each class has one reason to change. A **controller** maps HTTP and delegates; a **service** holds business logic; an **Eloquent model** represents persistence. Controllers contain no business logic; validation lives in a **Form Request**, output shaping in an **API Resource**.

## 2. Open-Closed Principle (OCP)

Open for extension, closed for modification. Add behavior with a new strategy bound in the container rather than growing a `match`/`if-else` over an enum. See [strategy-pattern.md](strategy-pattern.md).

## 3. Liskov Substitution Principle (LSP)

A dependency resolved by its interface works for any implementation without `instanceof` special-casing.

## 4. Interface Segregation Principle (ISP)

Prefer small, focused interfaces (a service exposing only the methods a collaborator needs) over one fat contract.

## 5. Dependency Inversion Principle (DIP)

Depend on abstractions (interfaces), not concretes. Type-hint an interface in the constructor and **bind it in a `ServiceProvider`**; never `new` a collaborator that has dependencies. See [code-conventions.md](code-conventions.md).

## 6. Composition over inheritance

Compose by injecting collaborating services into a controller or façade service. Use **traits** for cross-cutting reuse sparingly, and reserve inheritance for genuine is-a relationships; don't build deep model/service hierarchies.

## 7. Don't Repeat Yourself (DRY)

Move shared concerns into middleware, Form Requests, API Resources, query scopes, or shared classes; don't copy validation or mapping across features.

## 8. Separation of Concerns (SoC)

Each feature is its own module/namespace (see [project-structure.md](project-structure.md)); controller/service/model layering keeps web, business, and persistence concerns distinct. See [module-model-ownership.md](module-model-ownership.md) for the ownership corollary.

## 9. Law of Demeter (LoD)

A controller talks to its service; the service talks to its model. Don't reach through a returned model into nested relations in a controller, and don't query a foreign model from a controller.

## 10. Keep It Simple, Stupid (KISS)

Prefer idiomatic Laravel — Eloquent relations, Form Requests, API Resources, `config()` — over clever metaprogramming. Keep methods short and typed (PHP type declarations everywhere).
