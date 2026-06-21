# Design principles

The principles every change in `src/` should be measured against. SOLID first, then broader architectural guidance specific to a NestJS module-per-feature codebase. When a design decision is contentious, point at the principle that resolves it.

## 1. Single Responsibility Principle (SRP)

Each class, function, or module should have one reason to change.

## 2. Open-Closed Principle (OCP)

Software entities should be open for extension but closed for modification. Use the strategy pattern when a new behavior is needed rather than adding `if/else` or `switch` blocks.

## 3. Liskov Substitution Principle (LSP)

Objects of a superclass should be replaceable with objects of its subclasses without breaking the application.

## 4. Interface Segregation Principle (ISP)

Clients should not be forced to depend on methods they do not use. Create small, specific interfaces rather than one massive "god interface."

## 5. Dependency Inversion Principle (DIP)

Depend on abstractions (interfaces), not on concrete implementations. NestJS DI makes this the default: inject an interface-typed provider, not a concrete class you `new` up.

## 6. Composition over inheritance

Favor combining objects (composition) over extending classes (inheritance). Instead of deep inheritance trees for services, inject multiple smaller services into a controller or façade service.

## 7. Don't Repeat Yourself (DRY)

Every piece of knowledge has a single representation. Move shared logic into pipes, interceptors, or guards; shared functions into utility modules.

## 8. Separation of Concerns (SoC)

Each feature is encapsulated in its own NestJS module.

## 9. Law of Demeter (LoD)

A module should not know about the inner workings of the objects it manipulates — the principle of least knowledge.

## 10. Keep It Simple, Stupid (KISS)

Prioritize readability and standard NestJS patterns over clever-but-obscure TypeScript tricks.
