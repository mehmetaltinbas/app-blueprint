# Test design

Feature tests boot the real Laravel application against a real database and drive it over HTTP. Only the boundaries the app can't control in tests — third-party services (email, OAuth, AI, payments) — are faked.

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

## Conventions

- `RefreshDatabase` (or explicit cleanup) between tests so tests don't depend on order.
- No conditional logic inside a test method — it reads top to bottom.
- Performance/load tests are out of scope for this layer.
