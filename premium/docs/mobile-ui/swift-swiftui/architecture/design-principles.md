# SOLID & design principles for component-based mobile UIs

These apply to any component-based mobile framework; examples use SwiftUI. "Component" means a UI unit (a presentational `View` struct); "screen" means a routed, full-page `View`; "view model" means an `ObservableObject` that owns a screen's state and logic.

For how an individual screen/component is authored, see [component-conventions.md](component-conventions.md); for the source-tree layout, see [project-structure.md](project-structure.md).

## 1. Single Responsibility Principle (SRP)

A screen, component, or view model has one reason to change.
Separate logic from presentation: a **screen** wires data and navigation through its **view model**; a **component** renders. Move data fetching and complex state into an `ObservableObject` view model, not the view `body`.

## 2. Open-Closed Principle (OCP)

Add behavior by composing a new `View` or strategy rather than growing `if/switch` blocks inside a `body`.

## 3. Liskov Substitution Principle (LSP)

A view typed to a protocol (its dependency contract) is substitutable for any conforming implementation without special-casing.

## 4. Interface Segregation Principle (ISP)

Type a view's inputs to the minimal shape it renders, not one fat "everything" model. Small input contracts keep components reusable.

## 5. Dependency Inversion Principle (DIP)

Depend on abstractions — a protocol, an injected view model, or `@Environment` — not on concrete singletons reached inside a `View`. Inject services through an initializer or the environment, not a direct reference to a constructed client.

## 6. Composition over inheritance

SwiftUI composes. Build screens from small `View` structs; share behavior with view modifiers, child views, and protocols — never class inheritance. Views are value-type structs; there is no view hierarchy to subclass.

## 7. Don't Repeat Yourself (DRY)

Abstract recurring UI into shared views (`PrimaryButton`, `ScreenContainer`, `Card`) and view modifiers, and recurring logic into view models/utilities. See [shared-module-usage.md](shared-module-usage.md). Avoid premature abstraction — DRY up once a pattern actually repeats.

## 8. Separation of Concerns (SoC)

Each feature is its own module (see [project-structure.md](project-structure.md)). Keep navigation, presentation (`Views/`), and data/business logic (`ViewModels/`) in distinct places.

## 9. Law of Demeter (LoD)

A view talks to its "immediate friends." Avoid deep passing of data through many intermediate views — provide data through `@EnvironmentObject` or a view model to the views that need it, not through five intermediaries.

## 10. Keep It Simple, Stupid (KISS)

Prefer SwiftUI's primitives (`VStack`, `HStack`, `List`, `Button`, `NavigationStack`) and stack layout over bespoke abstractions. Reach for heavier patterns only when the simple ones genuinely fall short.
