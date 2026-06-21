# Design principles

The principles every change should be measured against, in Spring Boot idiom. SOLID first, then broader guidance for a layered, package-per-feature codebase. When a design decision is contentious, point at the principle that resolves it.

## 1. Single Responsibility Principle (SRP)

Each class has one reason to change. A `@RestController` maps HTTP and delegates; a `@Service` holds business logic; a `@Repository` owns persistence. Controllers contain no business logic.

## 2. Open-Closed Principle (OCP)

Open for extension, closed for modification. Add behavior with a new strategy bean rather than growing a `switch`/`if-else` over an enum. See [strategy-pattern.md](strategy-pattern.md).

## 3. Liskov Substitution Principle (LSP)

A bean injected by its interface works for any implementation without `instanceof` special-casing.

## 4. Interface Segregation Principle (ISP)

Prefer small, focused interfaces (a service exposing only the methods a collaborator needs) over one fat interface.

## 5. Dependency Inversion Principle (DIP)

Depend on abstractions (interfaces), not concretes. Spring's DI makes this the default — inject an interface-typed bean via the constructor, never `new` a collaborator. See [code-conventions.md](code-conventions.md).

## 6. Composition over inheritance

Compose behavior by injecting collaborating services into a controller or façade service, rather than building deep class hierarchies. Reserve inheritance for genuine is-a relationships (e.g. a mapped superclass for shared entity columns).

## 7. Don't Repeat Yourself (DRY)

Every piece of knowledge has a single representation. Move shared concerns into filters, interceptors, `@ControllerAdvice`, or shared utility classes; don't copy a mapping or validation across features.

## 8. Separation of Concerns (SoC)

Each feature is its own package (see [project-structure.md](project-structure.md)); the controller/service/repository layering keeps web, business, and persistence concerns distinct. See [module-model-ownership.md](module-model-ownership.md) for the ownership corollary.

## 9. Law of Demeter (LoD)

A controller talks to its service; the service talks to its repository. Don't reach through a returned entity into nested associations, and don't let a controller touch a repository.

## 10. Keep It Simple, Stupid (KISS)

Prefer idiomatic Spring — constructor injection, Spring Data derived queries, `@ConfigurationProperties` — over clever reflection or bespoke frameworks. Keep methods short and explicitly typed.
