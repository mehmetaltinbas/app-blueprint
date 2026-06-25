# Test design

How the test suite is structured. **Pick the layers that fit your project — run one, some, or all.**

## Test layers

- **Unit** — plain **xUnit**, no host — for pure, branchy logic (strategy types, calculators, mappers, validators). Construct the class directly and pass test doubles (a hand-written fake, or a mocking library like Moq/NSubstitute) for collaborators.
- **Integration** — **`WebApplicationFactory<Program>`** + a real database (Testcontainers), driven over HTTP — for wiring, auth middleware, queries, and full request flows. The default bulk for most apps.
- **Contract** (optional) — verify the app honors the shared API contract; useful when server and client live in separate repos or languages.

Rule of thumb: **pure & branchy → unit; wiring & I/O → integration.** A "unit" test that boots the host isn't one — keep those plain xUnit.

## One spec per endpoint

One test class per endpoint; the class name is the HTTP method + path. Every scenario — happy path, validation, edge cases — is a `[Fact]`/`[Theory]` in that one class. Cross-endpoint setup uses a **factory**, not another test.

## Factories vs. fixtures

- **Factories** build per-test domain state with randomized identifiers — the default for anything the system creates.
- **Fixtures** are static input the test treats as fixed (a large JSON body, a sample file). Read-only.

## Fake third-party boundaries

Replace anything that reaches the network with a fake registered via the test host's **`ConfigureTestServices`** (replacing the real `I<X>Client` registration). Assert on resulting state; reset between tests.

## No hardcoded literals when an enum/constant exists

If a value lives in a source enum or constant, reference it in the test instead of duplicating the literal — except where the literal is the test's subject (out-of-enum negative tests, external-SDK strings, HTTP status codes, asserted copy).
