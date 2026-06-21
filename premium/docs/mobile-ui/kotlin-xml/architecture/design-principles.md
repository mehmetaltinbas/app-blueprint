# SOLID & design principles for Kotlin/Android (View + XML)

These apply to a Kotlin Android app built on the View system with **MVVM**. "Screen" means a `Fragment` (or `Activity`); "view" means a `View`/`ViewGroup`; "ViewModel" holds a screen's state and logic.

For how an individual screen/view is authored, see [component-conventions.md](component-conventions.md); for the source-tree layout, see [project-structure.md](project-structure.md).

## 1. Single Responsibility Principle (SRP)

Each class has one reason to change. A **Fragment** binds views and observes state; a **ViewModel** holds state and business logic; a **repository** owns data. Never put business logic or data access in a Fragment/Activity.

## 2. Open-Closed Principle (OCP)

Add behavior with polymorphism — a `sealed class`/interface and new implementations — rather than growing a `when` over a type. Branch UI by binding to state, not by editing a giant `when` in the Fragment.

## 3. Liskov Substitution Principle (LSP)

A type behind an interface is substitutable wherever that interface is expected, with no `is`/`as` special-casing.

## 4. Interface Segregation Principle (ISP)

Prefer small, focused interfaces (a repository interface exposing only what a ViewModel needs) over one fat contract.

## 5. Dependency Inversion Principle (DIP)

A ViewModel depends on **interfaces** (a repository abstraction), injected via the DI framework (Hilt/Dagger) or the constructor — never a concrete singleton it reaches for. The View layer depends on the ViewModel, not the other way around.

## 6. Composition over inheritance

Compose custom `ViewGroup`s from child views and delegate to helpers; avoid deep `View` subclass hierarchies. Reuse layout via `<include>`/`<merge>` and shared styles, not base-Fragment inheritance chains.

## 7. Don't Repeat Yourself (DRY)

Centralize shared visuals in `themes.xml`/styles and shared layout in `<include>`-able XML; shared logic in use-cases/extensions. Don't copy a `when`-mapping or a formatting helper across screens.

## 8. Separation of Concerns (SoC)

Each feature is its own package/module (see [project-structure.md](project-structure.md)). MVVM keeps presentation (Fragment/XML), state (ViewModel), and data (repository) in distinct layers.

## 9. Law of Demeter (LoD)

A Fragment talks to its ViewModel; the ViewModel talks to its repository. Don't reach through a model into nested objects, and don't let a View know about repositories.

## 10. Keep It Simple, Stupid (KISS)

Prefer idiomatic Android — ViewBinding, `ConstraintLayout`, `RecyclerView`, `StateFlow`/`LiveData` — over bespoke frameworks. Keep functions short and explicitly typed.
