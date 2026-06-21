# Design principles

The principles every change is measured against, in FastAPI idiom. Recurring theme: **routers stay thin; the real work lives in service functions/classes**, and dependencies arrive through `Depends`.

## 1. Single Responsibility Principle (SRP)

A router path operation validates I/O (via Pydantic) and delegates; it holds no business logic — that's a service. Each module has one reason to change.

## 2. Open-Closed Principle (OCP)

Add behavior with a new strategy/implementation rather than growing an `if/elif` chain. Express the contract as a `Protocol` or ABC and add implementations.

## 3. Liskov Substitution Principle (LSP)

Any implementation of a `Protocol`/ABC is usable wherever that protocol is expected, without isinstance special-casing.

## 4. Interface Segregation Principle (ISP)

Prefer small, focused `Protocol`s over one fat interface. A function depends only on the methods it actually calls.

## 5. Dependency Inversion Principle (DIP)

Service code depends on **abstractions injected via `Depends`**, not on concretes it constructs. A path operation receives its dependencies as parameters (`db = Depends(get_db)`); business logic receives a protocol-typed collaborator, never a hard-wired client. See [code-conventions.md](code-conventions.md).

## 6. Composition over inheritance

Compose small functions and inject collaborators. Use inheritance only for Pydantic model reuse (a response extending `ResponseBase`) and ABCs — not deep service hierarchies.

## 7. Don't Repeat Yourself (DRY)

Shared logic goes in `utils/` or a dependency; recurring validation in a Pydantic validator or a reusable `Depends`. Don't copy a query between two services.

## 8. Separation of Concerns (SoC)

Each feature is its own package: `routers/`, `services/`, `schemas/`.

## 9. Law of Demeter (LoD)

A router talks to its service; the service talks to its repository. Don't reach through a returned model into nested internals.

## 10. Keep It Simple, Stupid (KISS)

Prefer idiomatic FastAPI (`Depends`, Pydantic, `response_model`) over bespoke frameworks. Keep functions short and explicitly typed.
