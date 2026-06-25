# Database models

Conventions for how data models are declared, named, and exposed through the API. The goal is one stable shape per concept across model, service, DTO, and wire — so a field can be renamed in one obvious place. These rules are independent of which driver or ORM you use.

## Foreign key naming

### Rule

Two names per foreign key, by layer:

- **Model field, service code, type**: `<relation>` — names the related entity (and an ORM preload works as `<Relation>`).
- **Wire (response JSON, request DTOs, route params)**: `<relation>Id` — a string id, expressed via the struct's `json:"<relation>Id"` tag on a DTO.

The wire never exposes a bare `<relation>` object for a foreign key; DTOs carry `<relation>Id`.

## Enum fields from the typed-string enum

### Rule

A constrained field is sourced from a Go typed-string enum — a named type with a set of `const` members. The enum is the single source of truth — used by the model, the request validator, and the strategy keys.

```go
// ❌ a bare string drifts and accepts anything
type <Model> struct { Status string }

// ✅ a typed enum: defined values are the only valid ones
type <Enum> string

const (
    <Enum><EnumValue> <Enum> = "<enumValue>"
    // ...
)

type <Model> struct { Status <Enum> }
```

Validation (binding tags or an explicit check) and the strategy registry key off the same `<Enum>` type.

## Serialization transform — DTOs over raw rows

### Rule

A model row never becomes the HTTP response directly. Each endpoint maps the model to a **response DTO** that (1) renames `<relation>` to `<relation>Id`, (2) drops internal/sensitive fields, and (3) collapses any preloaded relation to its id. The mapper is the single place the wire shape is decided.

```go
func to<Model>Dto(row <Model>) <Model>Dto {
    return <Model>Dto{
        Id:          row.Id,
        <Relation>Id: row.<Relation>Id,  // json:"<relation>Id"
        Status:      row.Status,
    }
}
```

### Why

- Returning raw rows leaks the persistence shape (internal columns, loaded relations) onto the wire and couples the API to the schema. A DTO is the stable contract — and the shared one lives in a shared contract package (see [project-structure.md](project-structure.md#exceptions)).

## DTOs and route params

### Rule

Request DTOs and route params use `<relation>Id` (validated by the binding tags/request schema), matching what clients receive in responses.

## Exceptions

- **Polymorphic foreign keys** (a field referring to one of several models via a discriminator) keep an `Id`-suffixed name everywhere, since there's no single relation to preload.
