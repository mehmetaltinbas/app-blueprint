# Test design

Integration tests boot the real Spring context against a real database and drive the app over HTTP. Only the boundaries the app can't control in tests — third-party clients (email, OAuth, AI, payments) — are replaced with stubs.

## Integration-first, against a real database

### Rule

The default test is a **`@SpringBootTest`** that loads the real application context and exercises an endpoint over HTTP (`MockMvc` or `TestRestTemplate`). The database is a **real instance via Testcontainers** (not H2/in-memory), so queries, transactions, and constraints run as in production.

### Why

- Covers the same code paths production runs — validation, security filters, mappers, and real SQL — not a mocked approximation.
- Testcontainers gives a production-like database per run, catching dialect- and constraint-specific bugs an in-memory store hides.

## One spec per endpoint

### Rule

One test class per endpoint; the class name and `@DisplayName` are the HTTP method + path. Every scenario of that endpoint — happy path, validation, edge cases — is a method in that one class. Cross-endpoint setup uses a **factory**, not another test.

```
src/test/java/com/<app>/<feature>/
  <Action>EndpointTest.java        # POST /<feature>/<action>
  factory/<Feature>Factory.java     # builds domain state via the app
  fixture/<name>.json               # static request bodies / seed data
```

## Stubs for third-party services

### Rule

Anything that would reach the network is replaced with a stub registered as a **`@MockBean`** (or a test `@Configuration` providing a fake implementation). Each stub is reset between tests so primed values don't bleed across.

### Why

- Tests stay deterministic and offline; the stub's recorded state is asserted on, rather than expectations baked into a mock.

## Factories vs. fixtures

### Rule

- **Factories** build *per-test* domain state through the app's own endpoints/services, with randomized identifiers — the default for anything the system creates.
- **Fixtures** are *static* input (a large JSON body, a sample file) the test treats as fixed. Read-only; no per-worker-unique ids.

## No hardcoded literals when an enum/constant exists

### Rule

If a value lives in a source enum or constant, the test imports it rather than duplicating the literal (`PaymentStatus.SUCCEEDED`, not `"SUCCEEDED"`). Keep literals only where the literal is the test's subject: deliberately out-of-enum values in negative tests, external-SDK contract strings, HTTP status codes, and asserted user-facing copy.

## Conventions

- Reset state between tests (`@Transactional` rollback or explicit cleanup) so tests don't depend on order.
- No conditional logic inside a test method — it reads top to bottom.
- Performance/load tests are out of scope for this layer.
