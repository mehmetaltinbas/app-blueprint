# No hardcoded values

How locale-specific, environment-specific, and configurable values are kept out of the source. Read this before writing a literal currency, locale, URL, or country code.

## Rule

Never hardcode configurable values in code. This includes currency codes, locale identifiers, country codes, pricing, and external URLs/credentials. Read them from **config** via `config('<file>.<key>')`, where config files under `config/` pull from `.env`.

```php
// config/billing.php
return [
    'default_currency' => env('BILLING_CURRENCY'),
    'provider_base_url' => env('BILLING_PROVIDER_URL'),
];

// usage
$currency = config('billing.default_currency');
```

## Why

Hardcoded values are hidden assumptions that are easy to miss in review and painful to change when a new market, region, or environment appears. Reading from config keeps the source of truth explicit and per-environment.

## How to apply

- **Per-entity values** (e.g. currency per plan): a **required** column with no DB default — the caller must always supply it (validated by a Form Request).
- **App-wide values** (a global default locale, a base URL): a key in a `config/` file, read via `config(...)` — never `env(...)` directly outside config files (config caching breaks `env()` calls at runtime).
- **Secrets**: `.env` referenced from config files, never committed literals.
- **Per-environment differences**: separate `.env` per environment, not `if (app()->environment('production'))` branches in domain code.

## Related rule for tests

When an enum or named constant already exists in the source, test code imports it rather than duplicating the literal. The exceptions (deliberately-invalid values in negative tests, external-SDK contract strings) are spelled out in [test-design.md](../testing/test-design.md).
