# No hardcoded values

How locale-specific, environment-specific, and configurable values are kept out of the source. Read this before writing a literal currency, locale, URL, or country code.

## Rule

Never hardcode configurable values in code. This includes currency codes, locale identifiers, country codes, pricing, and external URLs/credentials. Read them from a **single typed config module** that parses and validates `process.env` at startup.

```ts
// src/shared/config.ts — env is read and validated once, here
export const config = {
    defaultCurrency: required('DEFAULT_CURRENCY'),
    providerBaseUrl: required('PROVIDER_BASE_URL'),
} as const;

// usage
import { config } from 'src/shared/config';
const currency = config.defaultCurrency;
```

## Why

Hardcoded values are hidden assumptions that are easy to miss in review and painful to change when a new market, region, or environment appears. A single typed config module makes the source of truth explicit, validates required vars at boot (fail fast), and keeps `process.env` access out of feature code.

## How to apply

- **Per-entity values** (e.g. currency per plan): a **required** model field with no default — the caller must always supply it (validated by the request schema).
- **App-wide values** (a global default locale, a base URL): a key on the `config` object, imported where needed — never raw `process.env.X` scattered through features.
- **Secrets**: environment variables read by the config module, never committed literals.
- **Validate at startup**: the config module throws if a required var is missing, so a misconfiguration fails the boot rather than a request.

## Related rule for tests

When an enum or named constant already exists in `src/`, test code imports it rather than duplicating the literal. The exceptions (deliberately-invalid values in negative tests, external-SDK contract strings) are spelled out in [test-design.md](../testing/test-design.md).
