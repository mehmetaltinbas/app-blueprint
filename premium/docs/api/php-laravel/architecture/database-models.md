# Database models

Conventions for how Eloquent models are declared, named, and exposed through the API. The goal is one stable shape per concept across model, service, resource, and wire — so a field can be renamed in one obvious place.

## Foreign key naming

### Rule

Three names for a foreign key, by layer:

- **Database column**: `<relation>_id` — `snake_case`, the migration/table convention.
- **Eloquent relation**: `<relation>()` — the typed relationship method (`belongsTo`), traversed as `$model-><relation>`.
- **Wire (request/response JSON)**: `<relation>Id` — `camelCase`, produced by the API Resource.

The wire never exposes the full related model unless explicitly included; it carries `<relation>Id`.

## Models and relations

### Rule

A model is an `Eloquent\Model` owned by one feature ([module-model-ownership.md](module-model-ownership.md)). Declare relationships so they can be traversed when legitimately needed, and cast enum columns to PHP enums:

```php
class <Model> extends Model
{
    protected $casts = [
        'status' => <Enum>::class,          // enum cast — single source of allowed values
    ];

    public function <relation>(): BelongsTo
    {
        return $this->belongsTo(<Relation>::class);   // FK column inferred as <relation>_id
    }
}
```

## Enum columns from a PHP enum

### Rule

A constrained column is **cast to a PHP 8.1 backed enum** (`'status' => <Enum>::class`). The enum is the single source of truth — used by the cast, by Form Request validation (`Rule::enum(<Enum>::class)`), and by strategy keys. Never store a free string and validate by hand.

## API Resources shape the wire

### Rule

Models never become JSON directly. Each endpoint returns an **API Resource** (`<Model>Resource`) that maps the model to the wire shape — including `<relation>Id` from the relation/foreign key, and only the fields meant to be public.

```php
public function toArray($request): array
{
    return [
        'id'          => $this->id,
        '<relation>Id'=> $this-><relation>_id,
        'status'      => $this->status,        // backed enum serializes to its value
    ];
}
```

### Why

- Returning models leaks the persistence shape (hidden columns, loaded relations) onto the wire and couples the API to the schema. A Resource is the stable contract — and the shared DTO/contract lives in the repo-level `shared/` module (see [project-structure.md](project-structure.md#exceptions)).

## Mass assignment is explicit

### Rule

Set `$fillable` (or use guarded intent-named setters) so a request can't mass-assign arbitrary columns. Persist via DTOs/validated data, not the raw request array.

## Exceptions

- **Polymorphic relations** (`morphTo`) keep an `*_id` + `*_type` pair and an `Id`-suffixed name everywhere, since there's no single related type to traverse.
