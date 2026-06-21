# SOLID & design principles for component-based UIs

These apply to any component-based UI framework (React, Vue, Svelte, Angular, …). "Component" means a UI unit; "hook" means a reusable unit of stateful logic (a hook, composable, or store).

For how an individual component is authored (one return statement, extraction, no hardcoded values), see [component-conventions.md](component-conventions.md).

## 1. Single Responsibility Principle (SRP)

A component or hook should have one reason to change.
Separate logic from presentation. Move complex state management or data fetching out of the component and into a reusable logic unit (hook / composable / store).

## 2. Open-Closed Principle (OCP)

Software entities should be open for extension but closed for modification.
Use the strategy pattern when a new behavior is needed rather than adding `if/else` or `switch` blocks.

## 3. Liskov Substitution Principle (LSP)

Subtypes must be substitutable for their base types without affecting correctness.

## 4. Interface Segregation Principle (ISP)

Clients should not be forced to depend on methods or props they do not use.
Create small, specific prop/interface contracts rather than one massive "God interface." This prevents components from having to accept props that are irrelevant to their specific context.

## 5. Dependency Inversion Principle (DIP)

Depend on abstractions, not concretions.

# Architectural & design principles

## 6. Composition over inheritance

Component-based UIs are designed around a powerful composition model.
Avoid class-based inheritance. Share functionality through composition mechanisms — wrapper/higher-order components, render-prop/slot patterns, and (most commonly) reusable logic units and component composition.

## 7. Don't Repeat Yourself (DRY)

Reduce repetition of patterns and logic.
Abstract recurring UI patterns into shared components (e.g. `Card`, `Dialog`) and recurring logic into utility functions or reusable logic units. See [shared-module-usage.md](shared-module-usage.md). However, avoid "premature abstraction" — only DRY up code once a pattern repeats significantly.

## 8. Separation of Concerns (SoC)

The application should be split into distinct sections, each addressing a separate concern.
Adhere to a module-/feature-based architecture. Each feature should be encapsulated in its own module.

## 9. Law of Demeter (LoD)

A component should only talk to its "immediate friends."
Avoid "prop drilling" (passing data through 5 layers of components that don't need it). Use shared context or a state-management layer to provide data directly to the components that require it, preventing the middle-men from knowing too much.

## 10. Keep It Simple, Stupid (KISS)

Simplicity is the ultimate sophistication.
Prefer readable code over "clever" code. Use descriptive names, avoid deeply nested ternaries in markup, and don't introduce a heavy library (like a full form manager) if simple local state will suffice.
