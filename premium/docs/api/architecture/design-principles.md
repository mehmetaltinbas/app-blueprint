# Design principles

The principles every change in `src/` should be measured against. SOLID first, then broader architectural guidance specific to a NestJS module-per-feature codebase. When a design decision is contentious, point at the principle that resolves it.

## 1. Single Responsibility Principle (SRP)

Each class, function, or module should have one reason to change.

## 2. Open-Closed Principle (OCP)

Software entities should be open for extension but closed for modification. Use the strategy pattern when a new behavior is needed rather than adding `if/else` or `switch` blocks. See [strategy-pattern.md](strategy-pattern.md).

## 3. Liskov Substitution Principle (LSP)

Objects of a superclass should be replaceable with objects of its subclasses without breaking the application.

## 4. Interface Segregation Principle (ISP)

Clients should not be forced to depend on methods they do not use. Create small, specific interfaces rather than one massive "god interface" so classes never have to implement methods irrelevant to their context.

## 5. Dependency Inversion Principle (DIP)

Depend on abstractions (interfaces), not on concrete implementations.

## 6. Composition over inheritance

Favor polymorphic behavior and code reuse by combining objects (composition) rather than extending classes (inheritance). Instead of deep inheritance trees for services, inject multiple smaller services into a controller or façade service.

## 7. Don't Repeat Yourself (DRY)

Every piece of knowledge must have a single, unambiguous representation within the system. Move shared logic into pipes, interceptors, or guards. Use shared utility modules for common functions used across features.

## 8. Separation of Concerns (SoC)

Split the application into distinct sections, each addressing a separate concern. Adhere to the module-per-feature architecture — each feature is encapsulated in its own NestJS module. See [module-model-ownership.md](module-model-ownership.md) for the model-ownership corollary.

## 9. Law of Demeter (LoD)

A module should not know about the inner workings of the objects it manipulates — the principle of least knowledge.

## 10. Keep It Simple, Stupid (KISS)

Most systems work best when they are kept simple. Avoid over-engineering patterns or creating abstractions before they are truly necessary. Prioritize readability and standard NestJS patterns over clever-but-obscure TypeScript tricks.
