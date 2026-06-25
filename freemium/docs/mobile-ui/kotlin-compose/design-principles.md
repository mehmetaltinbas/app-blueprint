# SOLID & design principles for Compose (Kotlin + Jetpack Compose)

These apply to a Kotlin Android app built with Jetpack Compose and **MVVM** + unidirectional data flow. "Screen" means a routed composable; "component" means a reusable composable; "ViewModel" (an `androidx.lifecycle.ViewModel`) holds a screen's state and logic and exposes it as `StateFlow`/Compose state.

For how a screen/component is authored, see [component-conventions.md](component-conventions.md).

## 1. Single Responsibility Principle (SRP)

Each composable or class has one reason to change. A **screen composable** collects state and dispatches events; a **ViewModel** holds state and business logic; a **repository** owns data. Never put business logic or data access inside a composable body.

## 2. Open-Closed Principle (OCP)

Add behavior with polymorphism — a `sealed interface` of UI states and a `when` that maps each to a composable — rather than growing ad-hoc `if`/`else` inside one render.

## 3. Liskov Substitution Principle (LSP)

A type behind an interface is substitutable wherever that interface is expected, with no `is`/`as` special-casing.

## 4. Interface Segregation Principle (ISP)

A composable takes the minimal state and event lambdas it needs, and a repository interface exposes only what a ViewModel uses — not one fat "everything" object.

## 5. Dependency Inversion Principle (DIP)

A ViewModel depends on **interfaces** (a repository abstraction), injected via Hilt or manually — never a concrete singleton it reaches for. Composables depend on hoisted state and event lambdas, not on constructed clients.

## 6. Composition over inheritance

Build screens from small composables and share behavior by **composing composables** and extracting `Modifier` extensions — never class inheritance. There is no composable subclassing; reuse is a function call.

## 7. Don't Repeat Yourself (DRY)

Centralize shared visuals in the `MaterialTheme`/design tokens and recurring UI in shared composables (`AppButton`, `AppScreen`, `Card`); recurring logic in use-cases/extensions. Avoid premature abstraction — DRY up once a pattern actually repeats.

## 8. Separation of Concerns (SoC)

Each feature is its own package/module. MVVM keeps presentation (composables), state (ViewModel), and data (repository) in distinct layers.

## 9. Law of Demeter (LoD)

A composable talks to its "immediate friends" — the state and lambdas hoisted into it. Avoid deep parameter drilling; provide data via a `CompositionLocal` or a scoped ViewModel. A composable never knows about repositories.

## 10. Keep It Simple, Stupid (KISS)

Prefer idiomatic Compose — `Column`/`Row`/`Box`, `LazyColumn`, `remember`, `StateFlow` collected with `collectAsStateWithLifecycle()` — over bespoke abstractions. Keep composables short, stateless where possible, and explicitly typed.
