# No hardcoded values

How locale-specific, environment-specific, and configurable values are kept out of the source. Read this before writing a literal currency, locale, URL, or country code.

## Rule

Never hardcode configurable values in code. This includes currency codes, locale identifiers, country codes, pricing, and external URLs/credentials. Bind them from configuration via **`@ConfigurationProperties`** (or `@Value` for one-offs), sourced from `application.yml` and the environment.

```java
@ConfigurationProperties(prefix = "billing")
public record BillingProperties(String defaultCurrency, URI providerBaseUrl) {}
```
```yaml
# application.yml
billing:
  default-currency: ${BILLING_CURRENCY}
  provider-base-url: ${BILLING_PROVIDER_URL}
```

## Why

Hardcoded values are hidden assumptions that are easy to miss in review and painful to change when a new market, region, or environment appears. Binding them at the edge keeps the source of truth explicit and per-environment.

## How to apply

- **Per-entity values** (e.g. currency per plan): a **required** entity column with no default — the caller must always supply it.
- **App-wide values** (a global default locale, a base URL): a typed `@ConfigurationProperties` bean, injected where needed.
- **Secrets**: environment variables referenced from `application.yml` (`${VAR}`), never committed literals.
- **Profiles**: use `application-<profile>.yml` for environment differences rather than `if (env.equals("prod"))` branches in code.

## Related rule for tests

When an enum or named constant already exists in the source, test code imports it rather than duplicating the literal. The exceptions (deliberately-invalid values in negative tests, external-SDK contract strings) are spelled out in [test-design.md](../testing/test-design.md).
