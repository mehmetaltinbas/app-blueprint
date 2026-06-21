# File conventions

How classes and small artifacts are split into files and namespaces. PSR-4 enforces some of this; the rest is convention.

## One class per file (PSR-4)

### Rule

Each `.php` file holds **one class/interface/enum/trait**, named to match the file, in a namespace matching its directory (PSR-4 autoloading requires this). Extend the spirit to *one cohesive type per file*.

### Why

- PSR-4 maps `App\Features\<Feature>\<Class>` to a single file, so a symbol search lands on its owning file; diffs stay small.

### Exceptions

- A tiny enum or value object used only by one class may still get its own file — PSR-4 expects it. When genuinely inseparable, keep them adjacent in the same namespace, one file each.

## Namespace-by-kind inside a feature

### Rule

Inside a feature namespace, group supporting artifacts into sub-namespaces by kind; the primary controller/service/model stay at the feature root (see [module-structure.md](module-structure.md)).

| Kind | Sub-namespace | Naming |
| --- | --- | --- |
| Form Request | `Requests/` | `<Action>Request` |
| API Resource | `Resources/` | `<Model>Resource` |
| DTO | `Dto/` | `<Name>Dto` / `<Name>Result` (readonly) |
| Enum | `Enums/` | `<Enum>` |
| Strategy | `Strategies/` | `<Name><Domain>Strategy` |

```
app/Features/<Feature>/
  <Feature>Controller.php
  <Feature>Service.php
  <Model>.php
  Requests/<Action>Request.php
  Resources/<Model>Resource.php
  Enums/<Enum>.php
```

## Naming

- Classes: `PascalCase`, filename matches. Controllers end `Controller`; services `Service`; requests `Request`; resources `Resource`; DTOs `Dto`/`Result`.
- Methods/properties/variables: `camelCase`. Constants/enum cases: per PHP convention (`SCREAMING_SNAKE_CASE` consts; PascalCase enum cases).
- Database columns and route segments: `snake_case`.

## Constants live in a named home, not scattered literals

### Rule

A value used in more than one place is a named constant (a class `const`, or a backed enum), referenced where needed — not a literal retyped at each site. See also [no-hardcoded-values.md](no-hardcoded-values.md).
