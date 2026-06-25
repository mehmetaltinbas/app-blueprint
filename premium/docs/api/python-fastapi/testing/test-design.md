# Test design

Integration tests drive the real FastAPI app through Starlette's `TestClient` against a real database. Only the boundaries the app can't control in tests — third-party clients — are faked.

## Test layers

**Use whichever layers fit your project — run one, some, or all.** A thin CRUD service might run only integration tests; a calculation-heavy domain leans on unit tests; a multi-repo or polyglot setup adds a contract layer. The blueprint describes each layer and when it pays off — you choose the mix.

- **Unit tests** — isolated, fast, no I/O — for *pure, branchy logic*: strategy classes, Pydantic validators, calculators and money/date math, mappers. See [Unit tests](#unit-tests).
- **Integration tests** (the bulk, below) — the real app + a real DB via `TestClient`, for wiring, dependency resolution, validation, and queries.
- **Contract tests** (thin) — verify the app honors the shared API contract. See [Contract tests](#contract-tests).

Rule of thumb: **pure & branchy → unit; wiring & I/O → integration.**

## Integration-first, against a real database

### Rule

The default test uses **`TestClient`** (or `httpx.AsyncClient`) against the real app, with a **real database** (Testcontainers or a dedicated test DB) and third-party dependencies swapped via **`app.dependency_overrides`**. Override `get_session` to point at the test DB; override service/client providers to inject fakes.

### Why

- Covers the same code paths production runs — dependency resolution, validation, the router, the service, the repository, and real SQL — not a mocked approximation.
- `dependency_overrides` swaps the real boundary for a fake at the same `Depends` seam production uses; no monkeypatching.

## One spec per endpoint

One test module per endpoint; the test names describe the method + path. Every scenario — happy path, validation, edge cases — is a test function in that one module. Cross-endpoint setup uses a **factory**, not another test.

## Unit tests

### Rule

Unit-test the **pure, complex logic** in isolation — no app, no DB: strategy classes (constructed directly), Pydantic validators, calculators, and a service's branching logic (instantiate it with an in-memory fake repository). Do **not** unit-test routers or repositories with mocks — those run under integration; mocking them tests the mocks.

```
tests/<feature>/unit/test_<name>.py
```

### Why

- A branchy calculator covered through HTTP + DB is slow; a direct test runs in milliseconds and pinpoints the branch.

## Contract tests

### Rule

Keep a thin layer that verifies the app honors the **shared API contract**. How much you need depends on your [repository topology](../../../shared/topology.md):

- **Monorepo / shared schemas** — clients build against the same schema, so drift is caught early; an explicit contract test is largely redundant.
- **Published package / codegen** (e.g. the OpenAPI schema shared with a TypeScript client) — server and client can drift. Assert the generated OpenAPI matches the agreed contract, run in CI.

## Factories vs. fixtures

- **Factories** build per-test domain state with randomized identifiers — the default for anything the system creates.
- **Fixtures** are static input (pytest fixtures or data files) the test treats as fixed. Read-only.

## Conventions

- Reset the database between tests so they don't depend on order.
- Import a source enum/constant rather than duplicating its literal, except where the literal is the test's subject (out-of-enum negative tests, external-SDK strings, HTTP status codes, asserted copy).
- Performance/load tests are out of scope for this layer.
