# Testing (critical operations)

Keep mobile testing **minimal and high-value**: cover the **critical operations** — the few flows the app must never break (sign-in, checkout, the primary create/submit action) — not every screen, widget, or branch. UI changes often; exhaustive UI tests are brittle.

## What to test

### Rule

- **Critical user flows, end-to-end** — with **`integration_test`** on a simulator/emulator: the handful of paths that, if broken, make the app unusable. One test per critical flow, against a test backend.
- **Complex pure logic** — unit-test non-trivial pure functions and notifiers directly (formatters, derived state, validation) with **`flutter_test`**; add a few **widget tests** for genuinely tricky presentational widgets. Skip the trivial ones.

### Why

- The critical flows are where a regression actually costs you; everything else is cheaper to catch by eye or in review.
- Pure logic and notifiers are fast and stable to test; navigation-heavy screens are not.

## What NOT to test

- Don't golden/snapshot or widget-test every widget — they churn, and brittle tests get deleted, not fixed.
- Don't chase a coverage percentage; chase the critical paths.

## How to apply

1. List your app's **critical operations** — usually 3–7.
2. Write **one `integration_test` per flow** on a simulator, with the backend stubbed or pointed at a test instance.
3. Add a few **`flutter_test` unit/widget tests** for genuinely complex pure logic and state.
4. Run them in CI on every push (or pre-release for the device-driven integration suite).
