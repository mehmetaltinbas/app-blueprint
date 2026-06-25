# Test design

How the test suite is structured. **Pick the layers that fit your project — run one, some, or all.**

## Test layers

- **Unit** — isolated, fast, no app boot — for pure, branchy logic (strategy implementations, calculators, mappers, validators).
- **End-to-end** — the real `AppModule` against a real database, driven over HTTP — for wiring, guards/pipes/filters, queries, and full request flows. The default bulk for most apps.
- **Contract** (optional) — verify the app honors the shared API contract; useful when server and client live in separate repos.

Rule of thumb: **pure & branchy → unit; wiring & I/O → e2e.** A small CRUD service might run only e2e tests.

## One spec per endpoint

One spec file per endpoint; the top-level `describe` is the HTTP method + path. Every scenario — happy path, validation, edge cases — is an `it` in that one file. Cross-endpoint setup uses a **factory**, not another spec. Tests live under `test/`, never `src/`.

## Factories vs. fixtures

- **Factories** build per-test domain state with randomized identifiers — the default for anything the system creates.
- **Fixtures** are static input the test treats as fixed (a large JSON body, a sample file). Read-only.

## Stub third-party boundaries

Replace anything that reaches the network (email, OAuth, AI, payments) with an in-memory **stub** swapped via Nest's `overrideProvider`; the app is driven with `supertest`. Assert on resulting state; reset stubs between tests.

## No hardcoded literals when an enum/constant exists

If a value lives in a `src/` enum or constant, import it in the test instead of duplicating the literal — except where the literal is the test's subject (out-of-enum negative tests, external-SDK strings, HTTP status codes, asserted copy).
