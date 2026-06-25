# Test design

Integration tests boot the real app via `WebApplicationFactory<Program>` against a real database and drive it over HTTP. Only the boundaries the app can't control in tests — third-party clients (email, OAuth, AI, payments) — are replaced with fakes.

## Test layers

**Use whichever layers fit your project — run one, some, or all.** A thin CRUD service might run only integration tests; a calculation-heavy domain leans on unit tests; a multi-repo or polyglot setup adds a contract layer. The blueprint describes each layer and when it pays off — you choose the mix.

Coverage is **integration-first** (the "testing trophy", not a unit-heavy pyramid) — but integration isn't the only layer:

- **Unit tests** — plain **xUnit**, no host — for *pure, branchy logic*: strategy types, mappers, calculators and money/date math, validators. See [Unit tests](#unit-tests).
- **Integration tests** (the bulk, below) — `WebApplicationFactory<Program>` + a real DB, for wiring, auth middleware, queries, and full request flows.
- **Contract tests** (thin) — verify the app honors the shared API contract. See [Contract tests](#contract-tests).

Rule of thumb: **pure and branchy → unit; wiring and I/O → integration.** A "unit" test that boots the host isn't one — keep those plain xUnit.

## Integration-first, against a real database

### Rule

The default test spins up a **`WebApplicationFactory<Program>`** that loads the real application and exercises an endpoint over HTTP (`factory.CreateClient()`). The database is a **real instance via Testcontainers** (not the in-memory provider/SQLite), so queries, transactions, and constraints run as in production.

### Why

- Covers the same code paths production runs — model validation, auth middleware, mappers, and real SQL — not a mocked approximation.
- Testcontainers gives a production-like database per run, catching provider- and constraint-specific bugs an in-memory store hides.

## One spec per endpoint

### Rule

One test class per endpoint; the class name is the HTTP method + path. Every scenario of that endpoint — happy path, validation, edge cases — is a `[Fact]`/`[Theory]` in that one class. Cross-endpoint setup uses a **factory**, not another test.

```
tests/<App>.Api.Tests/Features/<Feature>/
  <Action>EndpointTests.cs          # POST /<feature>/<action>
  Factories/<Feature>Factory.cs     # builds domain state via the app
  Fixtures/<name>.json              # static request bodies / seed data
```

## Fakes for third-party services

### Rule

Anything that would reach the network is replaced with a fake registered via the test host's **`ConfigureTestServices`** (replacing the real `I<X>Client` registration with a fake implementation). Each fake is reset between tests so primed values don't bleed across.

### Why

- Tests stay deterministic and offline; the fake's recorded state is asserted on, rather than expectations baked into a mock.

## Factories vs. fixtures

### Rule

- **Factories** build *per-test* domain state through the app's own endpoints/services, with randomized identifiers — the default for anything the system creates.
- **Fixtures** are *static* input (a large JSON body, a sample file) the test treats as fixed. Read-only; no per-worker-unique ids.

## No hardcoded literals when an enum/constant exists

### Rule

If a value lives in a source enum or constant, the test references it rather than duplicating the literal (`PaymentStatus.Succeeded`, not `"Succeeded"`). Keep literals only where the literal is the test's subject: deliberately out-of-enum values in negative tests, external-SDK contract strings, HTTP status codes, and asserted user-facing copy.

## Unit tests

### Rule

Unit-test the **pure, complex logic** as plain **xUnit** — **no host**, no database. Construct the class under test directly and pass test doubles (a hand-written fake, or a mocking library like Moq/NSubstitute) for its collaborators:

- **Strategy types** — each implementation's methods, `new`-ed directly.
- **Mappers** — entity ⇄ DTO.
- **Calculators & validators** — money, dates, scoring, formatting.
- A **service's branching logic** — `new <Feature>Service(fakeRepository, ...)` and assert on the returned `IResponseBase`.

```
tests/<App>.Api.Tests/Features/<Feature>/<Name>Tests.cs   # unit; no host
```

Do **not** unit-test controllers or repositories with mocks — those run under `WebApplicationFactory<Program>` against a real DB; mocking them tests the mocks.

### Why

- Booting the host for a branchy calculator costs seconds per test; a plain `new` test runs in milliseconds and pinpoints the branch.

## Contract tests

### Rule

Keep a thin layer that verifies the app honors the **shared API contract**. How much you need depends on your [repository topology](../../../shared/topology.md):

- **Monorepo / shared package** — clients build against the same contract types, so the compiler enforces it; an explicit contract test is largely redundant.
- **Published package / codegen** (e.g. an OpenAPI spec shared with a TypeScript client) — server and client can drift. Assert each endpoint's response matches the contract schema (or use a consumer-driven contract tool), run in CI against the published/generated version.

### Why

- Across a repo or language boundary, no compiler catches drift; a contract test turns silent drift into a failing build.

## Conventions

- Reset state between tests (a transaction rollback or explicit cleanup) so tests don't depend on order.
- No conditional logic inside a test method — it reads top to bottom.
- Performance/load tests are out of scope for this layer.
