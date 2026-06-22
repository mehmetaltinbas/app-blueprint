# Test design

Integration tests drive the real Express app over HTTP against a real database. Only the boundaries the app can't control in tests — third-party modules (email, OAuth, AI, payments) — are replaced with stubs.

## Integration-first, against a real database

### Rule

The default test builds the **real Express app** (via the same `app.ts`/composition root, with stubbed third-party deps) and drives it with **`supertest`** (`request(app).post('/...')`). The database is a **real instance** (Testcontainers or a dedicated test database), reset between tests — not an in-memory fake repository.

### Why

- Covers the same code paths production runs — middleware, validation, the controller, the service, the repository, and real SQL — not a mocked approximation.
- A real database exercises the repository implementation and constraints that a fake repository hides.

## One spec per endpoint

### Rule

One spec file per endpoint; the top-level `describe` is the HTTP method + path. Every scenario of that endpoint — happy path, validation, edge cases — is an `it` in that one file. Cross-endpoint setup uses a **factory**, not another spec.

```
test/<feature>/
  specs/<action>.spec.ts        # POST /<feature>/<action>
  factories/<feature>.factory.ts # builds domain state via the app
  fixtures/<name>.json           # static request bodies / seed data
```

## Stub third-party modules, inject via the composition root

### Rule

Build the app's test instance with **fake implementations of the third-party interfaces** passed through the composition root (the same seam production uses). A stub records calls and returns canned data; the spec asserts on resulting state. Reset stubs between tests.

### Why

- Because dependencies are injected (not imported as singletons), swapping a real client for a fake is a composition-root change — no module mocking required.

## Factories vs. fixtures

### Rule

- **Factories** build *per-test* domain state through the app's endpoints/services with randomized identifiers — the default for anything the system creates.
- **Fixtures** are *static* input (a large JSON body, a sample file) the test treats as fixed. Read-only; no per-worker-unique ids.

## No hardcoded literals when an enum/constant exists

### Rule

If a value lives in a source enum or constant, the test imports it rather than duplicating the literal (`PaymentStatus.SUCCEEDED`, not `'SUCCEEDED'`). Keep literals only where the literal is the test's subject: deliberately out-of-enum values in negative tests, external-SDK contract strings, HTTP status codes, and asserted user-facing copy.

## Conventions

- Reset the database between tests so they don't depend on order.
- No conditional logic inside an `it` — it reads top to bottom.
- Performance/load tests are out of scope for this layer.
