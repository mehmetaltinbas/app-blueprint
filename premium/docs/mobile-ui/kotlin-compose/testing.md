# Testing (critical operations)

Keep mobile testing **minimal and high-value**: cover the **critical operations** — the few flows the app must never break (sign-in, checkout, the primary create/submit action) — not every screen, composable, or branch. UI changes often; exhaustive UI tests are brittle.

## What to test

### Rule

- **Critical user flows, with Compose UI tests** — `createAndroidComposeRule<…>()` (for a full Activity/nav graph) or `createComposeRule()` (for a single screen) on an emulator: the handful of paths that, if broken, make the app unusable. One test per critical flow, driving the UI through `onNodeWithText`/`onNodeWithTag` and asserting on rendered state, against a test backend or fakes.
- **ViewModel and complex pure logic** — unit-test ViewModels and non-trivial pure functions directly with **JUnit** (no device needed): emitted state, derived values, validation, formatters. Skip the trivial ones.

### Why

- The critical flows are where a regression actually costs you; everything else is cheaper to catch by eye or in review.
- A ViewModel is a plain class — fast and stable to unit-test; composition-heavy screens are not.

## What NOT to test

- Don't snapshot or UI-test every composable — they churn, and brittle tests get deleted, not fixed.
- Don't chase a coverage percentage; chase the critical paths.

## How to apply

1. List your app's **critical operations** — usually 3–7.
2. Write **one Compose UI test per flow** on an emulator, with the backend stubbed or pointed at a test instance.
3. Add a few **JUnit unit tests** for ViewModels and genuinely complex pure logic.
4. Run them in CI on every push (or pre-release for the slower instrumented Compose suite).
