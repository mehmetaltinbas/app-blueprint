# Testing (critical operations)

Keep mobile testing **minimal and high-value**: cover the **critical operations** — the few flows the app must never break (sign-in, checkout, the primary create/submit action) — not every screen, view, or branch. UI changes often; exhaustive UI tests are brittle.

## What to test

### Rule

- **Critical user flows, end-to-end** — with **Espresso** (instrumented UI tests) on an emulator/device: the handful of paths that, if broken, make the app unusable. One test per critical flow, against a test backend.
- **ViewModel & pure logic** — unit-test ViewModels and non-trivial pure logic with **JUnit** (state transitions, derived state, validation, formatters), using fakes/Mockito for collaborators. ViewModels are plain classes — fast to test, no emulator needed.

### Why

- The critical flows are where a regression actually costs you; everything else is cheaper to catch by eye or in review.
- ViewModels hold the logic and run as plain JUnit; Espresso (slow, device-bound) is reserved for the few flows that justify it.

## What NOT to test

- Don't write an Espresso test for every screen — they're slow and brittle; reserve them for the critical paths.
- Don't chase a coverage percentage; chase the critical paths.

## How to apply

1. List your app's **critical operations** — usually 3–7.
2. Write **one Espresso test per critical flow** on an emulator, with the backend stubbed or pointed at a test instance.
3. **Unit-test the ViewModels** (JUnit) — fast feedback for the logic behind each screen.
4. Run JUnit on every push; run the Espresso suite in CI (or pre-release).
