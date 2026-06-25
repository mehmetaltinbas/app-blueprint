# Database models

Conventions for how models are declared, named, and exposed through the API. The goal is one stable shape per concept across model, service, schema, and wire — so a field can be renamed in one obvious place.

## Foreign key naming

### Rule

Three names for a foreign key, by layer:

- **Database column**: `<relation>_id` — `snake_case`, the table convention.
- **ORM relationship**: `<relation>` — the `relationship()` traversed as `model.<relation>`.
- **Wire (request/response schemas)**: `<relation>Id` (or `<relation>_id` if your API is snake-case) — pick one and apply it everywhere via the Pydantic schema.

The wire never exposes the full related model unless explicitly included.

## Models and relationships

### Rule

A model is owned by one feature ([module-model-ownership.md](module-model-ownership.md)). Declare relationships so they can be traversed when legitimately needed, and type enum columns with a Python enum:

```python
class <Model>(Base):
    id: Mapped[int] = mapped_column(primary_key=True)
    <relation>_id: Mapped[int] = mapped_column(ForeignKey("<relation>.id"))
    <relation>: Mapped["<Relation>"] = relationship()
    status: Mapped[<Enum>] = mapped_column(Enum(<Enum>))   # enum is the source of truth
```

## Enum columns from a Python enum

### Rule

A constrained column is mapped to a Python `enum.Enum` (`Enum(<Enum>)`) — the enum is the single source of truth, used by the column, the Pydantic schema, and the strategy keys. Never store a free string and validate by hand.

## Pydantic schemas are separate from models

### Rule

ORM models never cross the web boundary. Each endpoint takes and returns **Pydantic schemas** (in the feature's `schemas/` package); the path operation's `response_model` is the response schema. Build the response schema from the model with `model_validate` (`from_attributes=True`).

```python
class <Model>Response(ResponseBase):
    id: int
    <relation>Id: int
    status: <Enum>
```

### Why

- Returning ORM models leaks the persistence shape (lazy relationships, internal columns) onto the wire and couples the API to the schema. A schema is the stable contract — and the shared one lives in a shared contract package (see [project-structure.md](project-structure.md#exceptions)).

## Exceptions

- **Polymorphic associations** keep an `*_id` + `*_type` pair and an `Id`-suffixed name everywhere.
