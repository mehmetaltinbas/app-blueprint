# Design principles

The principles every change is measured against, in ASP.NET Core idiom. SOLID first, then broader guidance for a layered, folder-per-feature codebase.

## 1. Single Responsibility Principle (SRP)

Each class has one reason to change. An `[ApiController]` maps HTTP and delegates; a service holds business logic; a repository owns persistence. Controllers contain no business logic.

## 2. Open-Closed Principle (OCP)

Open for extension, closed for modification. Add behavior with a new strategy implementation rather than growing a `switch`/`if-else` over an enum.

## 3. Liskov Substitution Principle (LSP)

A dependency injected by its interface (`IXService`) works for any implementation without `is`/`as` special-casing.

## 4. Interface Segregation Principle (ISP)

Prefer small, focused interfaces (a service exposing only the methods a collaborator needs) over one fat interface.

## 5. Dependency Inversion Principle (DIP)

Depend on abstractions (interfaces), not concretes. The built-in DI container makes this the default — inject an interface-typed dependency via the constructor, never `new` a collaborator.

## 6. Composition over inheritance

Compose by injecting collaborating services rather than building deep class hierarchies. Reserve inheritance for genuine is-a relationships (e.g. a base entity for shared columns).

## 7. Don't Repeat Yourself (DRY)

Move shared concerns into middleware, filters, exception handlers, or shared helper classes; don't copy a mapping or validation across features.

## 8. Separation of Concerns (SoC)

Each feature is its own folder; the controller/service/repository layering keeps web, business, and persistence concerns distinct.

## 9. Law of Demeter (LoD)

A controller talks to its service; the service talks to its repository. Don't let a controller touch a repository, or reach through an entity into nested navigation properties.

## 10. Keep It Simple, Stupid (KISS)

Prefer idiomatic ASP.NET Core — constructor injection, EF Core LINQ queries, the Options pattern — over clever reflection or bespoke frameworks.
