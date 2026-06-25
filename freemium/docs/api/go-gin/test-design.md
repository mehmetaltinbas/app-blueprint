# Test design

How the test suite is structured. **Pick the layers that fit your project — run one, some, or all.**

## Test layers

- **Unit** — isolated, fast, no I/O — for pure, branchy logic (strategy implementations, calculators, mappers, validators). Construct a service with in-memory fake repositories — trivial, since dependencies are constructor-injected.
- **Integration** — the real Gin router against a real database, driven over HTTP — for wiring, middleware, endpoints, and queries. The default bulk for most apps.
- **Contract** (optional) — verify the app honors the shared API contract; useful when server and client live in separate repos.

Rule of thumb: **pure & branchy → unit; wiring & I/O → integration.** A small CRUD service might run only integration tests.

## One test file per endpoint

One test file per endpoint; the top-level test group is the HTTP method + path. Every scenario — happy path, validation, edge cases — is a sub-test (`t.Run(...)`) in that one file. Cross-endpoint setup uses a **factory**, not another test file.

## Factories vs. fixtures

- **Factories** build per-test domain state with randomized identifiers — the default for anything the system creates.
- **Fixtures** are static input the test treats as fixed (a large JSON body, a sample file under `testdata/`). Read-only.

## Stub third-party boundaries

Build the test app via the same **composition root**, passing fake implementations of the third-party interfaces; drive it with `net/http/httptest` and assert with `testify`. Assert on resulting state; reset fakes between tests.

## No hardcoded literals when an enum/constant exists

If a value lives in an `internal/` enum or constant, import it in the test instead of duplicating the literal — except where the literal is the test's subject (out-of-enum negative tests, external-SDK strings, HTTP status codes, asserted copy).
