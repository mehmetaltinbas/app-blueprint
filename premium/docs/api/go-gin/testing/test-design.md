# Test design

Integration tests drive the real Gin router over HTTP against a real database. Only the boundaries the app can't control in tests — third-party modules (email, OAuth, AI, payments) — are replaced with stubs.

## Test layers

**Use whichever layers fit your project — run one, some, or all.** A thin CRUD service might run only integration tests; a calculation-heavy domain leans on unit tests; a multi-repo or polyglot setup adds a contract layer. The blueprint describes each layer and when it pays off — you choose the mix.

Coverage is **integration-first** (the "testing trophy", not a unit-heavy pyramid) — but integration isn't the only layer:

- **Unit tests** — isolated, fast, no I/O — for *pure, branchy logic*: strategy implementations, calculators and money/date math, mappers/serializers, validators, non-trivial utilities. See [Unit tests](#unit-tests).
- **Integration tests** (the bulk, below) — the real router + real DB over HTTP, for wiring, endpoints, middleware, queries, and anything touching the framework or database.
- **Contract tests** (thin) — verify the app honors the shared API contract. See [Contract tests](#contract-tests).

Rule of thumb: **pure and branchy → unit; wiring and I/O → integration.** Don't mock your way to a green integration test — if it needs a real collaborator, it's an integration test, not a mock-heavy hybrid.

## Integration-first, against a real database

### Rule

The default test builds the **real `gin.Engine`** (via the same composition root, with stubbed third-party deps) and drives it with **`net/http/httptest`** (`httptest.NewRecorder()` + `router.ServeHTTP(rec, req)`), asserting with **`testify`**. The database is a **real instance** (Testcontainers or a dedicated test database), reset between tests — not an in-memory fake repository.

### Why

- Covers the same code paths production runs — middleware, binding/validation, the handler, the service, the repository, and real SQL — not a mocked approximation.
- A real database exercises the repository implementation and constraints that a fake repository hides.

## One test file per endpoint

### Rule

One test file per endpoint; the top-level test function group is the HTTP method + path. Every scenario of that endpoint — happy path, validation, edge cases — is a sub-test (`t.Run(...)`) in that one file. Cross-endpoint setup uses a **factory**, not another test file.

```
test/<feature>/
  <action>_test.go               # POST /<feature>/<action>
  factory.go                     # builds domain state via the app
  testdata/<name>.json           # static request bodies / seed data
```

## Stub third-party modules, inject via the composition root

### Rule

Build the app's test instance with **fake implementations of the third-party interfaces** passed through the composition root (the same seam production uses). A stub records calls and returns canned data; the test asserts on resulting state. Reset stubs between tests.

### Why

- Because dependencies are injected (not reached for as package-level singletons), swapping a real client for a fake is a composition-root change — no monkey-patching required. The fake just satisfies the same interface.

## Factories vs. fixtures

### Rule

- **Factories** build *per-test* domain state through the app's endpoints/services with randomized identifiers — the default for anything the system creates.
- **Fixtures** are *static* input (a large JSON body, a sample file under `testdata/`) the test treats as fixed. Read-only; no per-run-unique ids.

## No hardcoded literals when an enum/constant exists

### Rule

If a value lives in a source enum or constant, the test imports it rather than duplicating the literal (`PaymentStatusSucceeded`, not `"succeeded"`). Keep literals only where the literal is the test's subject: deliberately out-of-enum values in negative tests, external-SDK contract strings, HTTP status codes, and asserted user-facing copy.

## Unit tests

### Rule

Unit-test the **pure, complex logic** in isolation — no router boot, no database, no network:

- **Strategy implementations** — each `Kind()`'s methods, constructed directly.
- **Mappers / serializers** — entity → DTO transforms (`to<Model>Dto`).
- **Calculators & validators** — money, dates, scoring, formatting, validation rules.
- A **service's branching logic** — construct the service with **in-memory fake repositories/clients** (trivial, since dependencies are constructor-injected) and assert on the returned struct embedding `ResponseBase`.

Do **not** unit-test handlers, repositories, or framework wiring — those are integration's job; mocking them only tests your mocks.

```
test/<feature>/unit/<name>_test.go   # pure logic; fakes for collaborators
```

### Why

- Pure logic has many branches; covering each through HTTP is slow and indirect. A direct unit test is fast and pinpoints the failure.
- Constructor injection means a unit test passes in-memory fakes with no framework or DB — milliseconds, not seconds.

## Contract tests

### Rule

Keep a thin layer that verifies the app honors the **shared API contract**. How much you need depends on your [repository topology](../../../shared/topology.md):

- **Monorepo** — the shared types are imported directly, so the compiler already enforces the contract; an explicit contract test is largely redundant.
- **Published package / codegen** — server and client can drift (an app pinned to an old version, a stale generated client). Add tests asserting each endpoint's response matches the contract schema, run in CI against the published/generated version.

### Why

- Across a repo boundary, a type checker can't catch drift between server and client; a contract test turns silent drift into a failing build.

## Conventions

- Reset the database between tests so they don't depend on order.
- No conditional logic inside a sub-test — it reads top to bottom.
- Performance/load tests are out of scope for this layer.
