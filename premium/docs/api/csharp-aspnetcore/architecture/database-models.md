# Database models

Conventions for how EF Core entities are declared, named, and exposed through the API. The goal is one stable shape per concept across entity, service, DTO, and wire — so a field can be renamed in one obvious place.

## Foreign key naming

### Rule

Two names per foreign key, by layer:

- **Entity navigation property + FK property**: `<Relation>` — a typed navigation property to the related entity — alongside its scalar FK `<Relation>Id`. The owning entity points at both the object and its id.
- **Wire (request/response DTOs, route values)**: `<relation>Id` — a `long` id.

The wire never exposes the full navigation property; DTOs carry `<relation>Id`.

## Entities

### Rule

An entity is a POCO mapped by EF Core, owned by one feature ([module-model-ownership.md](module-model-ownership.md)). Relationships are declared with a navigation property plus its FK so they can be traversed when legitimately needed:

```csharp
public class <Model>
{
    public long Id { get; set; }
    public long <Relation>Id { get; set; }
    public <Relation> <Relation> { get; set; } = null!;
    public <Enum> Status { get; set; }
}
```

## Enum columns from the C# enum

### Rule

A constrained column is mapped to a **C# enum** stored as a string — the enum is the single source of truth. Configure it with `.HasConversion<string>()` in the `DbContext` mapping. Never store a raw string and validate by hand.

```csharp
modelBuilder.Entity<<Model>>()
    .Property(x => x.Status)
    .HasConversion<string>();
```

### Why

- The enum drives the column, the DTO validation, and the strategy keys at once; a new value is added in one place.
- Storing the **string** (not the ordinal) keeps the stored value stable when the enum is reordered.

## DTOs are separate from entities

### Rule

Entities never cross the web boundary. Each endpoint takes and returns **DTOs** (C# `record`s in the feature's `Dtos/` folder); a mapper converts entity ⇄ DTO. The response DTO carries `<relation>Id` (a `long`), produced from the FK during mapping.

```csharp
public record <Model>Response(long Id, long <Relation>Id, <Enum> Status) : IResponseBase
{
    public bool IsSuccess { get; init; } = true;
    public string Message { get; init; } = "";
}
```

### Why

- Exposing entities leaks the persistence shape (lazy-loaded navigations, internal fields) onto the wire and couples the API to the schema. A DTO is the stable contract — and the shared one lives in a shared contract package (see [project-structure.md](project-structure.md#exceptions)).

## Internal service code

### Rule

Inside services, queries and writes use the entity and its navigation property (`<Relation>`), while ids coming from the wire keep the `Id` suffix (`<relation>Id` route value → look up the `<Relation>`):

```csharp
var <relation> = await _featureService.ReadByIdAsync(<relation>Id);   // resolve the relation from the id
await _repository.AddAsync(new <Model> { <Relation>Id = <relation>.Id, ... });
```

## Exceptions

- **Polymorphic associations** (a field referring to one of several entity types via a discriminator) keep an `Id`-suffixed name everywhere, since there's no single navigation type to traverse.
