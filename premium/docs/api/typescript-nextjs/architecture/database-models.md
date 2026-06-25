# Database models

Conventions for how data models are declared, named, and exposed through the API. The goal is one stable shape per concept across model, service, DTO, and wire — so a field can be renamed in one obvious place. Independent of which ORM you use.

## Foreign key naming

### Rule

Two names per foreign key, by layer:

- **Model field, service code, type**: `<relation>` — names the related entity (an ORM `include` on `<relation>` works).
- **Wire (response JSON, request DTOs, route params)**: `<relation>Id` — a string id.

The wire never exposes a bare `<relation>` object; DTOs carry `<relation>Id`.

## Enum fields from the TypeScript enum

### Rule

A constrained field is sourced from a TypeScript enum — the column's allowed values and the request validator both derive from `Object.values(<Enum>)`. The enum is the single source of truth; never hardcode the string list.

## Serialization transform — DTOs over raw rows

### Rule

A model row never becomes the HTTP response directly. Each endpoint maps the model to a **response DTO** that (1) renames `<relation>` → `<relation>Id`, (2) drops internal/sensitive fields, and (3) collapses any included relation to its id. The mapper is the single place the wire shape is decided.

```ts
function to<Model>Dto(row: <Model>): <Model>Dto {
    return { id: row.id, <relation>Id: row.<relation>Id ?? row.<relation>?.id, status: row.status };
}
```

### Why

- Returning raw rows leaks the persistence shape onto the wire and couples the API to the schema. A DTO is the stable contract — and the shared one lives in a shared contract package (see [project-structure.md](project-structure.md#exceptions)).

## DTOs and route params

### Rule

Request DTOs and route params use `<relation>Id` (validated by the request schema), matching what clients receive in responses.

## Exceptions

- **Polymorphic foreign keys** keep an `Id`-suffixed name everywhere, since there's no single relation to include.
