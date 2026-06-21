# Design principles

The principles every change is measured against, in Spring Boot idiom. SOLID first, then broader guidance for a layered, package-per-feature codebase.

## 1. Single Responsibility Principle (SRP)

Each class has one reason to change. A `@RestController` maps HTTP and delegates; a `@Service` holds business logic; a `@Repository` owns persistence. Controllers contain no business logic.

## 2. Open-Closed Principle (OCP)

Open for extension, closed for modification. Add behavior with a new strategy bean rather than growing a `switch`/`if-else` over an enum.

## 3. Liskov Substitution Principle (LSP)

A bean injected by its interface works for any implementation without `instanceof` special-casing.

## 4. Interface Segregation Principle (ISP)

Prefer small, focused interfaces (a service exposing only the methods a collaborator needs) over one fat interface.

## 5. Dependency Inversion Principle (DIP)

Depend on abstractions (interfaces), not concretes. Spring's DI makes this the default — inject an interface-typed bean via the constructor, never `new` a collaborator.

## 6. Composition over inheritance

Compose by injecting collaborating services rather than building deep class hierarchies. Reserve inheritance for genuine is-a relationships (e.g. a mapped superclass for shared entity columns).

## 7. Don't Repeat Yourself (DRY)

Move shared concerns into filters, interceptors, `@ControllerAdvice`, or shared utility classes; don't copy a mapping or validation across features.

## 8. Separation of Concerns (SoC)

Each feature is its own package; the controller/service/repository layering keeps web, business, and persistence concerns distinct.

## 9. Law of Demeter (LoD)

A controller talks to its service; the service talks to its repository. Don't let a controller touch a repository, or reach through an entity into nested associations.

## 10. Keep It Simple, Stupid (KISS)

Prefer idiomatic Spring — constructor injection, Spring Data derived queries, `@ConfigurationProperties` — over clever reflection or bespoke frameworks.
