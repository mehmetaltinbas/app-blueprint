# SOLID & design principles for widget-based mobile UIs

These apply to any widget/component-based mobile framework; examples use Flutter. "Component" means a reusable widget; "screen" means a routed, full-page widget; "notifier"/"view-model" means a unit of stateful logic that widgets watch.

For how an individual screen/widget is authored, see [component-conventions.md](component-conventions.md); for the source-tree layout, see [project-structure.md](project-structure.md).

## 1. Single Responsibility Principle (SRP)

A screen, widget, or notifier has one reason to change.
Separate logic from presentation: a **screen** wires data and navigation; a **widget** renders. Move data fetching and complex state into a notifier/view-model, not the `build` method.

## 2. Open-Closed Principle (OCP)

Add behavior by composing a new widget or strategy rather than growing `if/else` or `switch` blocks inside a `build` method.

## 3. Liskov Substitution Principle (LSP)

A widget typed to a constructor/props contract is substitutable for any implementation of that contract without special-casing.

## 4. Interface Segregation Principle (ISP)

Type a widget's constructor parameters to the minimal shape it renders, not one fat "everything" object. Small parameter contracts keep widgets reusable.

## 5. Dependency Inversion Principle (DIP)

Depend on abstractions — constructor parameters, providers, or a notifier — not on concrete singletons reached inside a widget. Inject services through a Riverpod provider (or constructor injection), not a direct import of a constructed client.

## 6. Composition over inheritance

Flutter UIs compose. Build screens from small widgets; share behavior with widget composition (wrapper widgets, `builder`/`child` patterns) and providers — **never deep widget subclassing**.

## 7. Don't Repeat Yourself (DRY)

Abstract recurring UI into shared widgets (`AppButton`, `AppScaffold`, `AppCard`) and recurring logic into notifiers/utilities. See [shared-module-usage.md](shared-module-usage.md). Avoid premature abstraction — DRY up once a pattern actually repeats.

## 8. Separation of Concerns (SoC)

Each feature is its own module (see [project-structure.md](project-structure.md)). Keep navigation config, presentation, and data/business logic in distinct layers.

## 9. Law of Demeter (LoD)

A widget talks to its "immediate friends." Avoid deep parameter drilling — provide data through providers or a state layer to the widgets that need it, not through five intermediaries.

## 10. Keep It Simple, Stupid (KISS)

Prefer the framework's primitives (`Container`, `Text`, `Row`, `Column`, `ListView`) and flex layout over bespoke abstractions. Reach for heavier libraries only when simple patterns genuinely fall short.
