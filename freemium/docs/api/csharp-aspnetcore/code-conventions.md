# Code conventions

Cross-cutting rules for how code is shaped. These apply to every feature.

## Service method return types

### `ResponseBase`

`ResponseBase` is the shared envelope every service response implements — the one fixed type these docs define. It's an interface, `IResponseBase`, living in the `Shared/` namespace:

```csharp
// Shared/IResponseBase.cs
public interface IResponseBase
{
    bool IsSuccess { get; }
    string Message { get; }
}
```

- `IsSuccess` — whether the operation succeeded; the web layer branches on it without per-method type checks.
- `Message` — a human-readable result; logging and the global exception handler read the same property.

### Rule

Every public service method returns either an `IResponseBase` (for the no-data case) or a record that **implements `IResponseBase`** and adds the operation's data.

```csharp
public record Create<Model>Response(<Model>Dto Created<Model>) : IResponseBase
{
    public bool IsSuccess { get; init; } = true;
    public string Message { get; init; } = "";
}

public async Task<Create<Model>Response> CreateAsync(...)
{
    var saved = await _repository.AddAsync(...);
    return new Create<Model>Response(ToDto(saved)) { Message = "<Model> created." };
}
```

## Constructor injection, against interfaces, registered centrally

### Rule

Inject dependencies through the **constructor** into `private readonly` fields — never property injection or service-locator lookups. Depend on **interfaces** (`I<Feature>Service`, `I<Feature>Repository`), and register the concrete against the interface in `Program.cs`: `builder.Services.AddScoped<I<Feature>Service, <Feature>Service>()`.

```csharp
public class <Feature>Service : I<Feature>Service
{
    private readonly I<Feature>Repository _repository;
    public <Feature>Service(I<Feature>Repository repository) => _repository = repository;
}

// Program.cs
builder.Services.AddScoped<I<Feature>Service, <Feature>Service>();
builder.Services.AddScoped<I<Feature>Repository, <Feature>Repository>();
```

### Why

- Constructor injection makes dependencies explicit, supports `readonly` fields, and allows construction in tests without the DI container.
- Registering against the interface in one file is a single source of truth for wiring; depending on the concrete would defeat the seam.

## Namespaces & usings

### Rule

C# `using` directives are already absolute (fully-qualified namespaces) — there is no relative import to misuse. Keep namespaces organized by feature; avoid `global using` for feature types so each symbol's origin is explicit.
