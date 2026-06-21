# SOLID & design principles for component-based mobile UIs

These apply to any component-based mobile framework; examples use React Native. "Component" means a UI unit (a `View`-based component); "screen" means a routed, full-page component; "hook" means a reusable unit of stateful logic.

For how an individual screen/component is authored, see [component-conventions.md](component-conventions.md); for the source-tree layout, see [project-structure.md](project-structure.md).

## 1. Single Responsibility Principle (SRP)

A screen, component, or hook has one reason to change.
Separate logic from presentation: a **screen** wires data and navigation; a **component** renders. Move data fetching and complex state into a hook, not the view body.

## 2. Open-Closed Principle (OCP)

Add behavior by composing a new component or strategy rather than growing `if/else` or `switch` blocks inside a render.

## 3. Liskov Substitution Principle (LSP)

A component typed to a props contract is substitutable for any implementation of that contract without special-casing.

## 4. Interface Segregation Principle (ISP)

Type a component's props to the minimal shape it renders, not one fat "everything" object. Small prop contracts keep components reusable.

## 5. Dependency Inversion Principle (DIP)

Depend on abstractions — props, context, or a hook — not on concrete singletons reached inside a component. Inject services through a provider/context, not a direct import of a constructed client.

## 6. Composition over inheritance

Mobile UIs compose. Build screens from small components; share behavior with hooks and component composition (wrapper components, render-prop/children patterns) — never class inheritance.

## 7. Don't Repeat Yourself (DRY)

Abstract recurring UI into shared components (`Button`, `Screen`, `Card`) and recurring logic into hooks/utilities. See [shared-module-usage.md](shared-module-usage.md). Avoid premature abstraction — DRY up once a pattern actually repeats.

## 8. Separation of Concerns (SoC)

Each feature is its own module (see [project-structure.md](project-structure.md)). Keep navigation config, presentation, and data/business logic in distinct places.

## 9. Law of Demeter (LoD)

A component talks to its "immediate friends." Avoid deep prop drilling — provide data through context or a state layer to the components that need it, not through five intermediaries.

## 10. Keep It Simple, Stupid (KISS)

Prefer the framework's primitives (`View`, `Text`, `Pressable`, `FlatList`) and flexbox over bespoke abstractions. Reach for heavier libraries only when simple patterns genuinely fall short.
