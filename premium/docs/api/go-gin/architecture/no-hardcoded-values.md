# No hardcoded values

How locale-specific, environment-specific, and configurable values are kept out of the source. Read this before writing a literal currency, locale, URL, or country code.

## Rule

Never hardcode configurable values in code. This includes currency codes, locale identifiers, country codes, pricing, and external URLs/credentials. Read them from a **single typed config struct** that is loaded and validated from the environment once at startup.

```go
// internal/shared/config.go — env is read and validated once, here
type Config struct {
    DefaultCurrency string
    ProviderBaseUrl string
}

func LoadConfig() (Config, error) {
    cfg := Config{
        DefaultCurrency: os.Getenv("DEFAULT_CURRENCY"),
        ProviderBaseUrl: os.Getenv("PROVIDER_BASE_URL"),
    }
    if cfg.DefaultCurrency == "" || cfg.ProviderBaseUrl == "" {
        return Config{}, errors.New("missing required config")
    }
    return cfg, nil
}

// usage — Config is loaded in main.go and injected, not read ad hoc
currency := cfg.DefaultCurrency
```

## Why

Hardcoded values are hidden assumptions that are easy to miss in review and painful to change when a new market, region, or environment appears. A single typed config struct makes the source of truth explicit, validates required vars at boot (fail fast), and keeps `os.Getenv` out of feature code.

## How to apply

- **Per-entity values** (e.g. currency per plan): a **required** model field with no default — the caller must always supply it (validated by the binding tags/request schema).
- **App-wide values** (a global default locale, a base URL): a field on the `Config` struct, injected where needed — never raw `os.Getenv("X")` scattered through features.
- **Secrets**: environment variables read by the config loader, never committed literals.
- **Validate at startup**: `LoadConfig` returns an error if a required var is missing, so a misconfiguration fails the boot (`main.go` aborts) rather than a request.

## Related rule for tests

When an enum or named constant already exists in `internal/`, test code imports it rather than duplicating the literal. The exceptions (deliberately-invalid values in negative tests, external-SDK contract strings) are spelled out in [test-design.md](../testing/test-design.md).
