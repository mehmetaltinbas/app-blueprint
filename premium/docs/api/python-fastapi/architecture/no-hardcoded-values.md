# No hardcoded values

How locale-specific, environment-specific, and configurable values are kept out of the source. Read this before writing a literal currency, locale, URL, or country code.

## Rule

Never hardcode configurable values in code. This includes currency codes, locale identifiers, country codes, pricing, and external URLs/credentials. Read them from a **single Pydantic `Settings`** object that loads and validates the environment at startup.

```python
# app/shared/config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    default_currency: str
    database_url: str
    provider_base_url: str

settings = Settings()   # raises at import if a required var is missing
```

## Why

Hardcoded values are hidden assumptions that are painful to change when a new market or environment appears. A single `Settings` object makes the source of truth explicit, validates required vars at boot (fail fast), and keeps `os.environ` access out of feature code.

## How to apply

- **Per-entity values** (e.g. currency per plan): a **required** column with no default — the caller must always supply it.
- **App-wide values** (a default locale, a base URL): an attribute on `settings`, imported where needed — never `os.environ[...]` scattered through features.
- **Secrets**: loaded by `Settings` from the environment / a secrets file, never committed literals.
- **Per-environment differences**: separate `.env` files per environment, not `if settings.env == "prod"` branches in domain code.

## Related rule for tests

When an enum or named constant already exists in the source, test code imports it rather than duplicating the literal. The exceptions are spelled out in [test-design.md](../testing/test-design.md).
