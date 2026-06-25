# File conventions

How types and small artifacts are split into files and folders. C# enforces some of this by convention; the rest is discipline.

## One public type per file

### Rule

Each `.cs` file holds **one public type** — one class, interface, enum, or record — and the filename matches it (`<Feature>Service.cs`, `I<Feature>Service.cs`). Extend the spirit to *one cohesive type per file*.

### Why

- A symbol search lands on its owning file; diffs stay small; the folder tree reads as a list of types.

### Exceptions

- A small enum or record used only by one class, or the records of one sealed hierarchy, may sit beside it. When in doubt, split.

## Namespace-by-feature, folder-by-kind inside a feature

### Rule

Each type's namespace mirrors its feature folder (`<App>.Api.Features.<Feature>`); inside a feature, group supporting artifacts into sub-folders by kind. The primary controller/service/repository/entity stay at the feature root.

| Kind | Sub-folder | Naming |
| --- | --- | --- |
| Request/response DTO | `Dtos/` | `<Action>Request`, `<Model>Response` (records) |
| Enum | `Enums/` | `<Enum>` |
| Strategy | `Strategies/` | `<Name><Domain>Strategy` |
| Options/settings | `Settings/` | `<Feature>Settings` |
| Mapper | `Mappers/` | `<Model>Mapper` |

```
Features/<Feature>/
  <Feature>Controller.cs
  I<Feature>Service.cs
  <Feature>Service.cs
  I<Feature>Repository.cs
  <Feature>Repository.cs
  <Model>.cs
  Dtos/<Model>Response.cs
  Enums/<Enum>.cs
```

## Naming

- Types: PascalCase, filename matches; interfaces prefixed `I`. Controllers end `Controller`; services `Service`; repositories `Repository`; entities are the model name.
- Constants: `PascalCase` or `SCREAMING_SNAKE_CASE`, grouped in a `static class` or an enum.
- Methods/properties: PascalCase. Private fields: `_camelCase`. Locals/parameters: camelCase.

## No barrels; constants live in a named home

### Rule

Don't re-export types through aggregator files — reference each type by its own namespace so the origin stays explicit. A value used in more than one place is a named constant (a `public const`/`static readonly`, or an enum), referenced where needed — not a literal retyped at each site.
