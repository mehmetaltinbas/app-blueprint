# Test design

Feature tests boot the real Laravel application against a real database and drive it over HTTP. Only the boundaries the app can't control in tests — third-party services (email, OAuth, AI, payments) — are faked.

## Test layers

**Use whichever layers fit your project — run one, some, or all.** A thin CRUD service might run only feature tests; a calculation-heavy domain leans on unit tests; a multi-repo or polyglot setup adds a contract layer. The blueprint describes each layer and when it pays off — you choose the mix.

Coverage is **feature-test-first** (the "testing trophy", not a unit-heavy pyramid) — but feature tests aren't the only layer:

- **Unit tests** — `tests/Unit`, no app boot, no DB — for *pure, branchy logic*: strategy classes, mappers/transformers, calculators and money/date math, value objects, validators. See [Unit tests](#unit-tests).
- **Feature tests** (the bulk, below) — the real app + a real DB over HTTP, for wiring, middleware, Form Request validation, queries, and full flows.
- **Contract tests** (thin) — verify the app honors the shared API contract. See [Contract tests](#contract-tests).

Rule of thumb: **pure and branchy → unit; wiring and I/O → feature.** A "unit" test that hits the database is a feature test — keep `tests/Unit` free of the framework and DB.

## Feature-test-first, against a real database

### Rule

The default test is a **feature test** (PHPUnit or Pest) that hits an endpoint via the HTTP test client (`$this->postJson('/api/...')`) with the real application. The database is a real instance refreshed per test with the **`RefreshDatabase`** trait (migrations run; transactions roll back), not a mocked repository.

### Why

- Covers the same code paths production runs — middleware, Form Request validation, the controller, the service, and real SQL — not a mocked approximation.
- A real database exercises migrations, casts, and constraints that an array-backed fake hides.

## One spec per endpoint

### Rule

One test class per endpoint; the class/`describe` name is the HTTP method + path. Every scenario of that endpoint — happy path, validation, edge cases — is a test method in that one class. Cross-endpoint setup uses a **factory**, not another test.

```
tests/Feature/<Feature>/
  <Action>Test.php           # POST /api/<feature>/<action>
database/factories/
  <Model>Factory.php          # builds domain state
```

## Fake third-party services

### Rule

Anything that reaches the network is faked with Laravel's test fakes — `Http::fake()`, `Mail::fake()`, `Queue::fake()`, `Event::fake()`, or a bound test double in the container — and asserted on (`Http::assertSent(...)`). Each fake is per-test; nothing bleeds across.

## Factories vs. fixtures

### Rule

- **Model factories** build *per-test* domain state with randomized attributes — the default for anything the system creates.
- **Fixtures** are *static* input (a large JSON body, a sample file) the test treats as fixed. Read-only; no per-test-unique ids.

## No hardcoded literals when an enum/constant exists

### Rule

If a value lives in a source enum or constant, the test imports it rather than duplicating the literal (`PaymentStatus::Succeeded`, not `'succeeded'`). Keep literals only where the literal is the test's subject: deliberately out-of-enum values in negative tests, external-SDK contract strings, HTTP status codes, and asserted user-facing copy.

## Unit tests

### Rule

Unit-test the **pure, complex logic** in `tests/Unit` — no `RefreshDatabase`, no HTTP, no container boot. Construct the class directly and pass fakes for its dependencies:

- **Strategy classes** — each implementation's methods, `new`-ed directly.
- **Mappers / API-resource transforms**, **calculators & validators**, **value objects**.
- A **service's branching logic** — `new <Feature>Service($fakeRepository, ...)` and assert on the returned `ResponseBase`.

```
tests/Unit/<Feature>/<Name>Test.php   # pure logic; fakes for collaborators
```

Do **not** unit-test controllers or Eloquent against a fake — those run in feature tests against a real DB; faking them tests the fakes.

### Why

- A branchy calculator covered through HTTP + DB is slow; a plain `new` test runs in milliseconds and pinpoints the branch.

## Contract tests

### Rule

Keep a thin layer that verifies the app honors the **shared API contract**. How much you need depends on your [repository topology](../../../shared/topology.md):

- **Monorepo / shared package** — clients build against the same contract types, so drift is caught at build time; an explicit contract test is largely redundant.
- **Published package / codegen** — server and client can drift. Assert each endpoint's response matches the contract schema, run in CI against the published/generated version.

### Why

- Across a repo boundary, nothing catches drift automatically; a contract test turns silent drift into a failing build.

## Conventions

- `RefreshDatabase` (or explicit cleanup) between tests so tests don't depend on order.
- No conditional logic inside a test method — it reads top to bottom.
- Performance/load tests are out of scope for this layer.
