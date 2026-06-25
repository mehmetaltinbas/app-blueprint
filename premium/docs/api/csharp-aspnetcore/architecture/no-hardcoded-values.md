# No hardcoded values

How locale-specific, environment-specific, and configurable values are kept out of the source. Read this before writing a literal currency, locale, URL, or country code.

## Rule

Never hardcode configurable values in code. This includes currency codes, locale identifiers, country codes, pricing, and external URLs/credentials. Bind them from configuration via the **Options pattern** — a `<Feature>Settings` class bound from `appsettings.json` and the environment, injected as `IOptions<<Feature>Settings>`. Required values are **validated at startup** so a missing setting fails fast, not at first use.

```csharp
// Settings/BillingSettings.cs
public class BillingSettings
{
    [Required] public string DefaultCurrency { get; init; } = "";
    [Required] public Uri ProviderBaseUrl { get; init; } = null!;
}

// Program.cs
builder.Services.AddOptions<BillingSettings>()
    .Bind(builder.Configuration.GetSection("Billing"))
    .ValidateDataAnnotations()
    .ValidateOnStart();
```
```jsonc
// appsettings.json
{
  "Billing": {
    "DefaultCurrency": "",          // from env: Billing__DefaultCurrency
    "ProviderBaseUrl": ""           // from env: Billing__ProviderBaseUrl
  }
}
```

## Why

Hardcoded values are hidden assumptions that are easy to miss in review and painful to change when a new market, region, or environment appears. Binding them at the edge keeps the source of truth explicit and per-environment.

## How to apply

- **Per-entity values** (e.g. currency per plan): a **required** entity column with no default — the caller must always supply it.
- **App-wide values** (a global default locale, a base URL): a typed `<Feature>Settings` bound via the Options pattern, injected as `IOptions<<Feature>Settings>` where needed.
- **Secrets**: environment variables (or a secret store) bound into settings, never committed literals.
- **Environments**: use `appsettings.<Environment>.json` for environment differences rather than `if (env == "Production")` branches in code.

## Related rule for tests

When an enum or named constant already exists in the source, test code references it rather than duplicating the literal. The exceptions (deliberately-invalid values in negative tests, external-SDK contract strings) are spelled out in [test-design.md](../testing/test-design.md).
