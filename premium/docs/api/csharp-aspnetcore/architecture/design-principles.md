# Design principles

The principles every change should be measured against, in ASP.NET Core idiom. SOLID first, then broader guidance for a layered, folder-per-feature codebase. When a design decision is contentious, point at the principle that resolves it.

## 1. Single Responsibility Principle (SRP)

Each class has one reason to change. An `[ApiController]` maps HTTP and delegates; a service holds business logic; a repository owns persistence. Controllers contain no business logic.

## 2. Open-Closed Principle (OCP)

Open for extension, closed for modification. Add behavior with a new strategy implementation rather than growing a `switch`/`if-else` over an enum. See [strategy-pattern.md](strategy-pattern.md).

## 3. Liskov Substitution Principle (LSP)

A dependency injected by its interface (`IXService`) works for any implementation without `is`/`as` special-casing.

## 4. Interface Segregation Principle (ISP)

Prefer small, focused interfaces (a service exposing only the methods a collaborator needs) over one fat interface.

## 5. Dependency Inversion Principle (DIP)

Depend on abstractions (interfaces), not concretes. The built-in DI container makes this the default — inject an interface-typed dependency via the constructor, never `new` a collaborator. See [code-conventions.md](code-conventions.md).

## 6. Composition over inheritance

Compose behavior by injecting collaborating services into a controller or façade service, rather than building deep class hierarchies. Reserve inheritance for genuine is-a relationships (e.g. a base entity for shared columns).

## 7. Don't Repeat Yourself (DRY)

Every piece of knowledge has a single representation. Move shared concerns into middleware, filters, exception handlers, or shared helper classes; don't copy a mapping or validation across features.

## 8. Separation of Concerns (SoC)

Each feature is its own folder (see [project-structure.md](project-structure.md)); the controller/service/repository layering keeps web, business, and persistence concerns distinct. See [module-model-ownership.md](module-model-ownership.md) for the ownership corollary.

## 9. Law of Demeter (LoD)

A controller talks to its service; the service talks to its repository. Don't reach through a returned entity into nested navigation properties, and don't let a controller touch a repository.

## 10. Keep It Simple, Stupid (KISS)

Prefer idiomatic ASP.NET Core — constructor injection, EF Core LINQ queries, the Options pattern — over clever reflection or bespoke frameworks. Keep methods short and explicitly typed; use `async`/`await` for I/O.
