# Test design

How the test suite is structured. **Pick the layers that fit your project — run one, some, or all.**

## Test layers

- **Unit** — plain **JUnit**, no Spring context — for pure, branchy logic (strategy beans, calculators, mappers, validators). Construct the class directly and pass test doubles (a hand-written fake, or Mockito) for collaborators.
- **Integration** — **`@SpringBootTest`** + a real database (Testcontainers), driven over HTTP — for wiring, security filters, queries, and full request flows. The default bulk for most apps.
- **Contract** (optional) — verify the app honors the shared API contract; useful when server and client live in separate repos or languages.

Rule of thumb: **pure & branchy → unit; wiring & I/O → integration.** A "unit" test that boots Spring isn't one — keep those plain JUnit.

## One spec per endpoint

One test class per endpoint; the class name / `@DisplayName` is the HTTP method + path. Every scenario — happy path, validation, edge cases — is a method in that one class. Cross-endpoint setup uses a **factory**, not another test.

## Factories vs. fixtures

- **Factories** build per-test domain state with randomized identifiers — the default for anything the system creates.
- **Fixtures** are static input the test treats as fixed (a large JSON body, a sample file). Read-only.

## Stub third-party boundaries

Replace anything that reaches the network with a stub registered as a **`@MockBean`** (or a test `@Configuration`). Assert on resulting state; reset between tests.

## No hardcoded literals when an enum/constant exists

If a value lives in a source enum or constant, import it in the test instead of duplicating the literal — except where the literal is the test's subject (out-of-enum negative tests, external-SDK strings, HTTP status codes, asserted copy).
