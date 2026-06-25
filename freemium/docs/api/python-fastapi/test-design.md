# Test design

How the test suite is structured. **Pick the layers that fit your project — run one, some, or all.**

## Test layers

- **Unit** — isolated, fast, no I/O — for pure, branchy logic (strategy classes, calculators, Pydantic validators, mappers). Call the function/class directly with fake collaborators.
- **Integration** — the real app against a real database, driven through Starlette's **`TestClient`** — for wiring, dependency resolution, validation, and queries. The default bulk for most apps.
- **Contract** (optional) — verify the app honors the shared API contract; useful when server and client live in separate repos.

Rule of thumb: **pure & branchy → unit; wiring & I/O → integration.** A small CRUD service might run only integration tests.

## One spec per endpoint

One test module per endpoint; the test names describe the method + path. Every scenario — happy path, validation, edge cases — is a test function in that one module. Cross-endpoint setup uses a **factory**, not another test.

## Factories vs. fixtures

- **Factories** build per-test domain state with randomized identifiers — the default for anything the system creates.
- **Fixtures** are static input the test treats as fixed (a large JSON body, a sample file) — pytest fixtures or data files. Read-only.

## Stub third-party boundaries

Swap dependencies (DB session, external clients) with fakes via **`app.dependency_overrides`** — the same `Depends` seam production uses; no monkeypatching required. Assert on resulting state; reset overrides between tests.

## No hardcoded literals when an enum/constant exists

If a value lives in a source enum or constant, import it in the test instead of duplicating the literal — except where the literal is the test's subject (out-of-enum negative tests, external-SDK strings, HTTP status codes, asserted copy).
