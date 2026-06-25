# Test design

End-to-end tests boot the real Nest application against a real database and drive it over HTTP. Only the boundaries the app cannot control in tests — third-party SDKs (email provider, OAuth provider, AI provider, payment provider) — are replaced with in-memory stubs.

## Test layers

**Use whichever layers fit your project — run one, some, or all.** A thin CRUD service might run only end-to-end tests; a calculation-heavy domain leans on unit tests; a multi-repo or polyglot setup adds a contract layer. The blueprint describes each layer and when it pays off — you choose the mix.

Coverage is **end-to-end-first** (the "testing trophy", not a unit-heavy pyramid) — most coverage comes from the e2e specs below. But e2e isn't the only layer:

- **Unit tests** — isolated, fast, no app boot — for *pure, branchy logic*: strategy implementations, mappers, calculators and money/date math, validators, non-trivial utilities. See [Unit tests](#unit-tests).
- **End-to-end tests** (the bulk, below) — the real `AppModule` + real DB over HTTP, for wiring, guards/pipes/filters, queries, and full request flows.
- **Contract tests** (thin) — verify the app honors the shared API contract. See [Contract tests](#contract-tests).

Rule of thumb: **pure and branchy → unit; wiring and I/O → e2e.** The two are complementary — a strategy with eight branches gets a fast unit test for the branches *and* is covered end-to-end through the endpoint that uses it.

## All tests live under `test/` — never under `src/`

Every test file lives in the `test/` tree. **Do not place any test (`*.spec.ts`, `*.e2e-spec.ts`, or otherwise) under `src/`.** `src/` holds only production code; mixing specs in pollutes the module tree and the production build surface. If a pure function, strategy, or service warrants direct coverage, add a **unit spec** under the owning feature's `test/<feature>/unit/` (see [Unit tests](#unit-tests)) — still inside `test/`, never beside the source. This rule overrides any older note suggesting unit specs may sit next to the source.

## Goals

- Cover the same code paths production runs, including pipes, guards, filters, and database queries.
- Stay deterministic: no network calls to third parties, no shared state between tests.
- Stay parallel-safe: multiple Jest workers can run at once without colliding on data.

## Scope and granularity

- **One spec file per endpoint.** A spec exercises a single route. The top-level `describe` is the HTTP method + path of that endpoint.
- **The filename must match the endpoint, not the scenario.** Name the file after the endpoint's action segment: `POST /<feature>/<action>` → `test/<feature>/specs/<action>.e2e-spec.ts`. Never create a topic- or scenario-named spec for an existing endpoint — every scenario of that endpoint, including validation and edge cases, is an additional `it` in the endpoint's one file.
- **Multiple scenarios per file.** Each `it` block is one behavior of that endpoint.
- **No cross-endpoint flows in a single spec.** When a scenario requires a prior endpoint to have run (e.g. needs a signed-in user), use a factory, not another spec.
- **Cron jobs use a directory per cron, one spec file per branch.** A scheduled job has no route and typically fans out to several sub-handlers, so it gets its own directory named `<cron>-cron/` and one spec file per sub-handler/branch of that cron, named after the branch. The top-level `describe` is `Cron: <label> (<cronMethod> → <subHandler>)`. Example: `<cronMethod>()` → `test/<feature>/specs/<cron>-cron/` containing `<branch-a>.e2e-spec.ts`, `<branch-b>.e2e-spec.ts`. Scenarios of a branch are `it` blocks within that branch's file. The job is invoked directly through a factory (e.g. `run<Feature>Cron`) — it is not reachable over HTTP.

## Directory layout

`test/` mirrors `src/` **feature-first**: each feature gets its own folder containing the test artifacts that belong to it (clients, factories, fixtures, specs, stubs, types). `test/shared/` holds genuinely cross-cutting infra, the same role `src/shared/` plays in the source tree.

```
test/
  app-setup.ts                       boots the Nest app, wires stubs, returns a TestAppContext
  jest-e2e.json                      Jest config
  shared/                            cross-cutting test infra (mirrors src/shared/)
    clients/                         response shape, auth/session helpers used by every client
    factories/                       constants/types shared across factories (e.g. DEFAULT_TEST_PASSWORD)
    setup/                           Jest hooks: per-worker DB naming, per-test cleanup, reference seeding
    types/                           TestAppContext and other cross-feature types
  <feature>/                         one folder per src/ feature
    clients/                         thin HTTP client (one file per controller) — mirrors the production DTO exactly
    factories/                       helpers that produce realistic domain state via the clients
    fixtures/                        pre-built static data the tests treat as fixed input (e.g. test/<feature>/fixtures/<name>.fixture.ts)
    specs/                           one .e2e-spec.ts per endpoint; cron specs in <cron>-cron/ subfolder
    stubs/                           in-memory stub for the external SDK this feature wraps in src/
```

### Placement rules

- **clients** — live under the feature whose controller they wrap. One client method per route, body typed as the exact production DTO.
- **factories** — live under the feature whose domain object they return: a `signedInUser`/`user` factory → `test/<auth-feature>/factories/`; a `<modelA>With<ModelB>` factory → `test/<featureA>/factories/`.
- **fixtures** — live under the feature whose data they represent (`test/<feature>/fixtures/<name>.fixture.ts`). The setup layer imports them from there to seed reference data.
- **stubs** — mirror the `src/` provider location for each external SDK: a payment-provider stub → `test/<payment-feature>/stubs/` (counterpart of the production payment-provider client), email-provider → `test/<email-feature>/stubs/`, AI-provider → `test/<ai-feature>/stubs/`, OAuth-provider → `test/<auth-feature>/stubs/`, exchange-rate-provider → `test/<rate-feature>/stubs/`. Stub interfaces sit next to each stub in `types/`.
- **shared** — anything consumed by ≥2 features and not owned by any single one. Today that's auth/response helpers, the default test password, `TestAppContext`, and the Jest setup + DB plumbing.
- **Cross-feature imports between test folders are fine** (e.g. a `<featureA>/specs/<action>.e2e-spec.ts` importing from `<featureB>/factories/`) — they mirror the same cross-module imports that already exist in `src/`.

Each directory has a single responsibility. Specs depend on clients, factories, stubs, and fixtures — never the other way around.

## Application lifecycle

- Each spec creates its own Nest application in `beforeAll` and closes it in `afterAll`. This gives every spec file an isolated process-level state (caches, in-memory queues, request counters) at the cost of a small startup per file.
- The app uses the real `AppModule`. Only the third-party clients listed under _Stubs_ below are swapped via Nest's `overrideProvider`.
- Rate limiting is disabled under test: `ThrottlerModule` is configured with `skipIf: NODE_ENV === 'test'`, and `ThrottlerGuard` is additionally overridden to always allow. This means a spec's scenario count is not capped by per-route rate limits — all scenarios for an endpoint stay in its single file.

## Database strategy

- Tests target a real local database instance managed by the test infra, reset before every e2e run (via `pretest:e2e`) so each run starts from a known state.
- The DB **name** is suffixed with the Jest worker id, so parallel workers never write to the same database.
- Before every test, all data is wiped and reference data is re-seeded. Tests do not depend on data left behind by earlier tests.
- The database connection is owned by a Nest provider with an `OnModuleDestroy` hook, so `app.close()` disconnects cleanly and the Jest worker exits without leaking handles. See [database-provider.md](../architecture/database-provider.md).

## Stubs for third-party services

Anything that would otherwise reach the network is replaced with an in-memory stub registered via `overrideProvider`:

Each stub exposes a `reset()` method called between tests so primed values from one test never bleed into the next. Each stub's interface sits next to it in `test/<feature>/stubs/types/` so specs depend on the contract, not the implementation.

## Test clients

A _client_ is a thin wrapper around `supertest` that exposes one method per endpoint of a feature (`<FeatureA>Client`, `<FeatureB>Client`, …). Clients:

- Hide the HTTP transport (path, method, header shape, session extraction) from specs.
- Return a normalized response object with `status`, `body`, and any auth tokens/cookies already parsed out.
- Are constructed once per spec from the `Server` returned by `app.getHttpServer()`.

Specs never call `supertest` directly. Adding a new endpoint means adding one method to its feature's client.

A client is a **1:1 mirror of its controller**: exactly one method per controller route, and the body parameter is typed as the **exact production DTO** (no widening, `Omit`, optionalizing, or defaulting). Never add methods that don't map to a route (no raw escape hatches). Negative/validation specs send the bad payload through the real method and localize the deliberate contract violation in the spec with a cast — e.g. `client.<action>(session, { partial } as <Action>Dto)` for a missing field, or pass a runtime-invalid value of the correct type.

## Factories

A _factory_ produces realistic domain state by composing one or more client calls. The canonical example is _create a signed-in user_: sign up → read the verification code from the email-provider stub → verify → sign in → return the session and credentials.

- Factories live under the feature whose domain object they return. They are the only legitimate way for a spec to reach beyond its own endpoint.
- Factories accept overrides so a spec can pin specific fields (e.g. a known userName) while leaving the rest randomized.
- Factories throw with descriptive errors when any underlying call fails, so setup failures are not mistaken for assertion failures.

## Test data

There are two distinct sources of test data, and they should not be confused:

- **Factories** generate _per-test_ data with randomized identifiers (userName, email) derived from a UUID. Use a factory whenever the data represents a unique domain entity created by the system under test. This is the default — most data should come from here.
- **Fixtures** are _pre-built static data_ that the test treats as a fixed input or seed. Fixtures live under the feature whose data they represent (e.g. `test/<feature>/fixtures/<name>.fixture.ts`) and are described in the next section.

Reference data the app requires to function is loaded from a fixture and seeded by the setup layer, not by individual specs.

## Fixtures

A _fixture_ is pre-built static data or an asset the tests treat as a fixed input. Fixtures live under the feature whose data they represent (e.g. `test/<feature>/fixtures/<name>.fixture.ts`). The format follows the role:

- **Reference data seeded into the DB** — a `.ts` file exporting a typed constant, so it stays in sync with the schema enums it references.
- **Large request payloads** (a 200-line JSON body posted to an endpoint where only the accept/reject outcome matters) — a `.json` file.
- **Binary assets** (a sample PDF, audio clip, or image used to exercise upload/parsing endpoints) — the asset itself, named after what it represents.

Rules:

- Fixtures are **inputs you send or seed**, never **state you mutate**. They are read-only.
- Fixtures must not contain randomized identifiers that need to be unique across parallel workers. If a value needs to be unique per test, it belongs in a factory.
- A fixture has one home — under its owning feature's `fixtures/` folder. Specs and the setup layer both import from there. Do not duplicate fixture data into setup constants or spec files.

## Mocks (deliberately not present)

The codebase uses **stubs**, not mocks. The distinction:

- A **stub** returns canned answers; the spec asserts on the system's resulting state. Brittle only to behavior changes.
- A **mock** has expectations baked in (`expect(x).toHaveBeenCalledWith(...)`); the mock itself fails the test on a mismatch. Brittle to refactors that change _how_ a collaborator is called.

Why no `test/mocks/` folder:

- Every external boundary already has a stub (under the relevant feature's `stubs/` folder) that the spec can prime and read back. State-based assertions are sufficient.
- Mocks would couple specs to call shapes, making refactors harder without improving coverage.

If a future scenario genuinely requires interaction-based assertions (e.g. "this side-effecting call must happen exactly once before a retry"), the right move is to use Jest's `jest.fn()` inline in the spec — not to introduce a parallel `mocks/` tree. The taxonomy stays: stubs for external SDKs, factories for domain state, fixtures for static inputs.

## No hardcoded literals when a `src/` enum or constant exists

If a value lives in an enum or constant under `src/`, the test code must import and use it — never duplicate the literal in `test/`. This applies to every domain enum or named constant the production code already owns (statuses, type discriminators, allowed-value sets, default currency, language codes, etc.).

### Why

A test that hardcodes `'READY'`, `'USD'`, or `'ALPHA'` is a silent fork of the source of truth. If `<Enum>.READY` is renamed to `<Enum>.COMPLETED`, the production code follows the refactor and the typecheck stays green — but the spec keeps asserting on the old literal and the test silently passes against the wrong domain. Importing the enum makes the test fail loudly the moment the underlying name changes, which is the entire point of having an enum.

### Proper scenarios that **must** stay hardcoded

Hardcoding is correct — and required — when the literal is the test's actual subject, not a stand-in for a domain value the production code owns. Concretely:

- **Negative / validation tests** that deliberately send an out-of-enum value: keep the cast pattern. Example: `{ ..., type: 'NOPE' as <Enum> }` to exercise the 400 path on an unsupported value. Using the enum here would defeat the test.
- **External SDK contract values**. A payment provider's status union is a string union owned by the SDK, not by us. `setNextChargeOutcome('requires_action')` correctly uses the SDK literal — importing our `<PaymentStatus>` enum would couple a stub to an unrelated domain.
- **External test-fixture identifiers**. A payment provider's test tokens (`'pm_test_card'`, `'pm_test_visa_4242'`) are provider-side fixtures, not values our enums describe.
- **Assertions on user-facing copy**. Asserting `expect(email.subject).toContain('attempt 1/6 failed')` or `expect(res.body.message).toBe('Invalid username.')` is asserting on the literal *output*, not on a domain enum value.
- **HTTP standards**. Status codes (`201`, `400`, `404`), methods, and path strings are HTTP-spec constants, not values our enums own.
- **Genuinely scenario-specific magic values**. A currency-guard test sets `currency: 'EUR'` because the *test scenario* is "what happens when a non-default-currency payment appears" — the literal `'EUR'` is the scenario, not a domain alias. (`'USD'` in the same test, by contrast, should still be `DEFAULT_CURRENCY` because the test is not "what happens when currency equals USD" — USD is just the steady-state value.)
- **Region/code strings** where no enum exists yet. If no validated set exists for a code yet, it stays a literal until one is introduced.

### How to apply

When writing or reviewing a test, for each string or numeric literal ask: *is there an enum or named constant in `src/` that means this exact thing?*

- **Yes** → import it. `<Enum>.READY`, `<Enum>.ALPHA`, `DEFAULT_CURRENCY`, `<Language>.ENGLISH`, etc.
- **No, and the literal is the actual subject of the test** (one of the cases above) → keep it hardcoded.
- **No, and there should be one** → the missing constant is the real problem. Add it in `src/` first; then use it from the test. Don't paper over an absent abstraction with a duplicated literal.

## Skipped tests

`it.skip` is reserved for tests that fail because of a **real bug in `src/`**, not for flaky or in-progress tests. Every skipped test must carry a comment that:

1. States the bug (file and symptom).
2. Explains why the production code is wrong, not why the test is wrong.
3. Describes the fix or the unblocking condition.

This keeps the skip list short, intentional, and actionable: each entry is a TODO pointing at production code.

## Unit tests

### Rule

Unit-test the **pure, complex logic** in isolation — no `AppModule`, no database, no HTTP. They still live under `test/` (never beside the source), in `test/<feature>/unit/`:

- **Strategy implementations** — each `kind`'s methods, constructed directly with `new`.
- **Mappers / serializers** — entity → DTO transforms.
- **Calculators & validators** — money, dates, scoring, formatting.
- A **service's branching logic** — construct the service directly, passing the same in-memory **stubs** the e2e layer uses for its collaborators, and assert on the returned `ResponseBase`.

```
test/<feature>/unit/<name>.spec.ts
```

Do **not** unit-test controllers, guards, or the DB layer — those run in the e2e specs; a `TestingModule` that mocks them only tests the mocks. Pure logic needs no stubs at all; a service unit test reuses the feature's existing stubs (still stubs, not mocks — see [Mocks (deliberately not present)](#mocks-deliberately-not-present)).

### Why

- A strategy with many branches is slow and indirect to cover through HTTP; a direct `new Strategy().method(...)` test runs in milliseconds and pinpoints the failing branch.

## Contract tests

### Rule

Keep a thin layer that verifies the app honors the **shared API contract**. How much you need depends on your [repository topology](../../../shared/topology.md):

- **Monorepo** — clients import the shared DTOs directly, so the type checker already enforces the contract; an explicit contract test is largely redundant.
- **Published package / codegen** — server and client can drift (an app pinned to an old contract version, a stale generated client). Add specs asserting each endpoint's response matches the contract schema, run in CI against the published/generated version.

### Why

- Across a repo boundary, the type checker can't catch drift; a contract test turns silent drift into a failing build.

## What tests do _not_ cover

- Performance and load tests are out of scope for this layer.

## Conventions

- File suffix is always `.e2e-spec.ts`.
- The top-level `describe` is the route (`'POST /<feature>/<action>'`), not a generic label.
- One assertion concept per `it`; multiple `expect`s are fine when they describe the same outcome.
- No conditional logic (`if`, `try/catch`) inside an `it` block — specs read top-to-bottom.
- Setup that more than one spec needs goes into a factory, not into a `beforeAll` copy-pasted across files.
