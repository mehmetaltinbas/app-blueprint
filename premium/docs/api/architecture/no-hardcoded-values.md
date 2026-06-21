# No hardcoded values

How locale-specific, environment-specific, and configurable values are kept out of the source tree. Read this any time you're about to write a literal currency, locale, URL, or country code.

## Rule

Never hardcode locale-specific, environment-specific, or otherwise configurable values anywhere in the application. This includes (but is not limited to):

- **Currency codes** (e.g. `'USD'`, `'TRY'`, `'EUR'`).
- **Locale identifiers** (e.g. `'en'`, `'tr'`).
- **Country codes, cities, addresses**.
- **Pricing values**.
- **API URLs** — use `ConfigService` or environment variables.

## Why

Hardcoded values create hidden assumptions that are easy to miss in code review and painful to find when requirements change — typically the moment a new market with a different currency comes online. Keeping these values explicit at the point of entry ensures the system stays flexible and the source of truth is always clear.

## How to apply

- **Per-entity values** (e.g. currency per record): store as a required field on that entity's model with no `default`. The caller must always provide it explicitly.
- **App-wide values** (e.g. a global default locale): use an environment variable accessed via `ConfigService`.
- **Never set a `default` on a model field** for values that could change between deployments, regions, or business decisions. Making the field required with no default forces the caller to be explicit, preventing silent assumptions.

## Related rule for tests

A parallel rule applies inside `test/`: when an enum or named constant already exists in `src/`, the test code must import it rather than duplicating the literal. The exceptions (negative-test casts, external SDK contracts, scenario-specific magic values) are spelled out in [test-design.md](../testing/test-design.md#no-hardcoded-literals-when-a-src-enum-or-constant-exists).
