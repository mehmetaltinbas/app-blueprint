# File conventions

How classes and small artifacts are split into files and packages. Java enforces some of this; the rest is convention.

## One public type per file (enforced)

### Rule

Each `.java` file holds **one public type** — one class, interface, enum, or record — and the filename matches it. Java requires this for public types; extend the spirit to *one cohesive type per file* even when a helper could be package-private.

### Why

- A symbol search lands on its owning file; diffs stay small; the package tree reads as a list of types.

### Exceptions

- A small enum or record used only by one class, or a `sealed` interface's permitted records, may sit beside it as non-public nested or same-file types. When in doubt, split.

## Package-by-kind inside a feature

### Rule

Inside a feature package, group the supporting artifacts into sub-packages by kind; the primary controller/service/repository/entity stay at the feature root (see [module-structure.md](module-structure.md)).

| Kind | Sub-package | Naming |
| --- | --- | --- |
| Request/response DTO | `dto/` | `<Action>Request`, `<Model>Response` (records) |
| Enum | `enums/` | `<Enum>` |
| Strategy | `strategy/` | `<Name><Domain>Strategy` |
| Config properties | `config/` | `<Feature>Properties` |
| Mapper | `mapper/` | `<Model>Mapper` |

```
com/<app>/<feature>/
  <Feature>Controller.java
  <Feature>Service.java
  <Feature>Repository.java
  <Model>.java
  dto/<Model>Response.java
  enums/<Enum>.java
  strategy/<Name><Domain>Strategy.java
```

## Naming

- Types: PascalCase, filename matches. Controllers end `Controller`; services `Service`; repositories `Repository`; entities are the model name; config `Properties`.
- Constants: `SCREAMING_SNAKE_CASE` (often grouped in a `final` constants class or an `enum`).
- Methods/fields: camelCase.

## Constants live in a named home, not scattered literals

### Rule

A value used in more than one place is a named constant (a `public static final` in a small constants holder, or an enum), imported where needed — not a literal retyped at each site. See also [no-hardcoded-values.md](no-hardcoded-values.md).
