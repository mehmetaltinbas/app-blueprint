# File conventions

How small, reusable artifacts — constants, utility functions, types, interfaces, enums — are split into files and where they live in `internal/`. These apply to anything that isn't a handler, service, repository, model, or DTO.

## Granularity

### Rule

**One concern per `.go` file.** Each file holds one cohesive concern: a set of related constants, one utility function (plus its private helpers), one type and its methods, one interface, one enum and its members.

- `<name>_constant.go` — a constant (or a related group)
- `<name>_util.go` — one utility function
- `<name>_type.go` — one type alias/struct
- `<name>.go` for an interface defined where it's consumed
- `<name>_enum.go` — one enum type and its `const` members

Files belong to the **package of the feature that owns them** — package-by-feature, not package-by-kind. **No re-export indirection** — Go has no barrels; callers import the owning package directly. The strategy registry is the one place that aggregates a list (see [strategy-pattern.md](strategy-pattern.md)).

### Why

- A search for the symbol lands on the file that owns it, not a 200-line aggregate.
- Renaming or moving one artifact doesn't disturb unrelated neighbors.
- Package-by-feature keeps import paths pointing at the owner, avoiding "import everything" churn.

## Placement

### Rule

Each kind of artifact lives in the feature package that owns it; cross-cutting ones live under `internal/shared/`.

| Kind | File | Naming |
| --- | --- | --- |
| Constant | `<name>_constant.go` | `<NAME>` exported PascalCase |
| Utility function | `<name>_util.go` | `<Name>` exported PascalCase |
| Type/struct | `<name>_type.go` | `<Name>` PascalCase |
| Interface | `<name>.go` | `<Name>` PascalCase |
| Enum | `<name>_enum.go` | `<Enum>` PascalCase |
| Request/response DTO | `dto.go` | `<Model>Dto` PascalCase |

The primary layer files stay at the package root: `handler.go`, `service.go`, `repository.go` (see [module-structure.md](module-structure.md)).

## Naming

- Filename is snake_case (e.g. `retry_limit_constant.go`); the slug describes the concern's identity, not its kind.
- **Exported identifiers are PascalCase** (`RetryLimit`, `PaymentStatus`); unexported ones are camelCase. Package names are short, lower-case, single words.

## When to extract vs. when to inline

- A private helper used in a single file can stay there unexported — the file still has one concern.
- The moment a helper is duplicated or referenced from a sibling file, extract it to its own `<name>_util.go`.
