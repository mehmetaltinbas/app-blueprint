# Test design

How the test suite is structured. **Pick the layers that fit your project — run one, some, or all.**

## Test layers

- **Unit** — `tests/Unit`, no app boot, no DB — for pure, branchy logic (strategy classes, calculators, mappers, value objects, validators). Construct the class directly and pass fakes for its dependencies.
- **Feature** — the real Laravel app against a real database (**`RefreshDatabase`**), driven over HTTP — for wiring, middleware, Form Request validation, and queries. The default bulk for most apps.
- **Contract** (optional) — verify the app honors the shared API contract; useful when server and client live in separate repos.

Rule of thumb: **pure & branchy → unit; wiring & I/O → feature.** A "unit" test that hits the database is a feature test — keep `tests/Unit` framework- and DB-free.

## One spec per endpoint

One test class per endpoint; the class/`describe` name is the HTTP method + path. Every scenario — happy path, validation, edge cases — is a test method in that one class. Cross-endpoint setup uses a **factory**, not another test.

## Factories vs. fixtures

- **Model factories** build per-test domain state with randomized attributes — the default for anything the system creates.
- **Fixtures** are static input the test treats as fixed (a large JSON body, a sample file). Read-only.

## Fake third-party boundaries

Replace anything that reaches the network with Laravel's test fakes — `Http::fake()`, `Mail::fake()`, `Queue::fake()` — and assert on them (`Http::assertSent(...)`). Each fake is per-test.

## No hardcoded literals when an enum/constant exists

If a value lives in a source enum or constant, import it in the test instead of duplicating the literal — except where the literal is the test's subject (out-of-enum negative tests, external-SDK strings, HTTP status codes, asserted copy).
