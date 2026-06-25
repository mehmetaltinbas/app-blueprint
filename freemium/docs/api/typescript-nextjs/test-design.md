# Test design

How the test suite is structured. **Pick the layers that fit your project — run one, some, or all.**

## Test layers

- **Unit** — isolated, fast, no I/O — for pure, branchy logic in your service functions (calculators, mappers, validators). Call the function directly with fake collaborators.
- **Integration** — exercise a **route handler** or **server action** with the real database — either by importing and calling it with a `Request`, or end-to-end against the dev server. For wiring, validation, and queries.
- **End-to-end** — drive the running app in a browser with **Playwright** for the flows that matter. The default bulk for UI-driven features.
- **Contract** (optional) — verify the API honors the shared contract; useful when the backend and other clients live in separate repos.

Rule of thumb: **pure & branchy → unit; wiring & I/O → integration; user flows → e2e.** A small app might run only a few Playwright e2e tests.

## One spec per endpoint / flow

One spec file per route handler (or per user flow for e2e); the top-level group names the method + path (or the flow). Every scenario is a case in that one file. Cross-test setup uses a **factory**, not another spec.

## Factories vs. fixtures

- **Factories** build per-test domain state with randomized identifiers — the default for anything the system creates.
- **Fixtures** are static input the test treats as fixed (a large JSON body, a sample file). Read-only.

## Stub third-party boundaries

Replace anything that reaches the network (email, OAuth, AI, payments) with a fake — point the shared client module at a fake in tests. Assert on resulting state; reset between tests.

## No hardcoded literals when an enum/constant exists

If a value lives in a source enum or constant, import it in the test instead of duplicating the literal — except where the literal is the test's subject (out-of-enum negative tests, external-SDK strings, HTTP status codes, asserted copy).
