# Test design

How the app is tested across layers. Because Next.js has no single app server like Express, the layers map to *calling route handlers* and *driving the running app*.

## Test layers

**Use whichever layers fit your project — run one, some, or all.** A small app might run only a few Playwright e2e tests; a calculation-heavy domain leans on unit tests. The blueprint describes each layer and when it pays off — you choose the mix.

- **Unit tests** — isolated, fast, no I/O — for *pure, branchy logic*: strategy implementations, mappers, calculators and money/date math, validators. Construct a service with in-memory fake repositories (trivial, since deps are imported/passed). See [Unit tests](#unit-tests).
- **Integration tests** — exercise a **route handler** (or server action) against a real database, by importing it and calling it with a `Request`. For wiring, validation, and queries.
- **End-to-end tests** — drive the running app in a browser with **Playwright** for the flows that matter.
- **Contract tests** (thin) — verify the app honors the shared API contract. See [Contract tests](#contract-tests).

Rule of thumb: **pure & branchy → unit; route wiring + DB → integration; user flows → e2e.**

## Integration: call the route handler

### Rule

Import the route handler and invoke it with a `Request`/`NextRequest` against a **real database** (Testcontainers or a dedicated test DB), with third-party clients pointed at fakes. Assert on the returned `Response`.

```ts
const res = await POST(new Request('http://t/api/<route>', { method: 'POST', body: JSON.stringify(dto) }));
expect(res.status).toBe(201);
```

## Unit tests

### Rule

Unit-test the **pure, complex logic** in isolation — no DB, no HTTP: strategy implementations, mappers (`to<Model>Dto`), calculators, validators, and a service's branching logic (construct it with in-memory fake repositories). Do **not** unit-test route handlers or the DB layer — those run in integration; mocking them tests the mocks.

```
src/features/<feature>/__tests__/<name>.test.ts   # pure logic; fakes for collaborators
```

### Why

- A strategy with many branches is slow to cover through HTTP; a direct test is milliseconds and pinpoints the branch.

## Contract tests

### Rule

Keep a thin layer that verifies the app honors the **shared API contract**. How much you need depends on your [repository topology](../../../shared/topology.md):

- **Monorepo** — the client imports the shared DTOs, so the type checker enforces the contract; an explicit contract test is largely redundant.
- **Published package / codegen** — server and client can drift. Assert each route's response matches the contract schema, run in CI against the published/generated version.

## Factories vs. fixtures

- **Factories** build per-test domain state with randomized identifiers — the default for anything the system creates.
- **Fixtures** are static input (a large JSON body, a sample file) the test treats as fixed. Read-only.

## Conventions

- Reset the database between integration tests so they don't depend on order.
- No conditional logic inside a test — it reads top to bottom.
- Performance/load tests are out of scope for this layer.
