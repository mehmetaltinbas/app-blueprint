# Testing (critical operations)

Keep UI testing **minimal and high-value**: cover the **critical operations** — the few flows the app must never break (sign-in, checkout, the primary create/submit action) — not every component, prop, or branch. UI changes often; exhaustive UI tests are brittle and slow you down.

## What to test

### Rule

- **Critical user flows, end-to-end** — with **Playwright** (or Cypress): the handful of paths that, if broken, make the app unusable. One test per critical flow, driven through the real browser against a test backend.
- **Complex pure logic** — unit-test non-trivial pure functions and hooks directly (formatters, derived state, validation) with Vitest/Jest + React Testing Library. Skip the trivial ones.

### Why

- The critical flows are where a regression actually costs you; everything else is cheaper to catch by eye or in review.
- Pure logic is fast and stable to unit-test; presentational markup is not.

## What NOT to test

- Don't snapshot or unit-test every component — they churn, and brittle tests get deleted, not fixed.
- Don't chase a coverage percentage; chase the critical paths.

## How to apply

1. List your app's **critical operations** — usually 3–7 (e.g. *sign in*, *complete checkout*, *create the core entity*).
2. Write **one end-to-end test per flow** through the real UI, with the backend stubbed or pointed at a test instance.
3. Add a few **unit tests** for any genuinely complex pure logic.
4. Run them in CI on every push — they're the safety net for "did I break the main flows?"
