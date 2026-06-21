# Database models

Conventions for how JPA entities are declared, named, and exposed through the API. The goal is one stable shape per concept across entity, service, DTO, and wire — so a field can be renamed in one obvious place.

## Foreign key naming

### Rule

Two names per foreign key, by layer:

- **Entity field / association**: `<relation>` — a typed association to the related entity (`@ManyToOne private <Relation> <relation>;`). The owning entity points at the object, not a bare id.
- **Wire (request/response DTOs, path variables)**: `<relation>Id` — a `Long` id.

The wire never exposes the full association; DTOs carry `<relation>Id`.

## Entities

### Rule

An entity is a `@Entity` class owned by one feature ([module-model-ownership.md](module-model-ownership.md)). Associations are declared with the JPA relation annotations so they can be traversed when legitimately needed:

```java
@Entity
public class <Model> {
    @Id @GeneratedValue private Long id;
    @ManyToOne(fetch = FetchType.LAZY) private <Relation> <relation>;
    @Enumerated(EnumType.STRING) private <Enum> status;
}
```

## Enum columns from the Java enum

### Rule

A constrained column is mapped to a **Java enum** with `@Enumerated(EnumType.STRING)` — the enum is the single source of truth. Never store a raw string and validate by hand.

### Why

- The enum drives the column, the DTO validation, and the strategy keys at once; a new value is added in one place.
- `EnumType.STRING` (not `ORDINAL`) keeps the stored value stable when the enum is reordered.

## DTOs are separate from entities

### Rule

Entities never cross the web boundary. Each endpoint takes and returns **DTOs** (Java `record`s in the feature's `dto/` package); a mapper converts entity ⇄ DTO. The response DTO carries `<relation>Id` (a `Long`), produced from the association during mapping.

```java
public record <Model>Response(Long id, Long <relation>Id, <Enum> status) implements ResponseBase { /* … */ }
```

### Why

- Exposing entities leaks the persistence shape (lazy proxies, internal fields) onto the wire and couples the API to the schema. A DTO is the stable contract — and the shared one lives in the repo-level `shared/` module (see [project-structure.md](project-structure.md#exceptions)).

## Internal service code

### Rule

Inside services, queries and writes use the entity and its association (`<relation>`), while ids coming from the wire keep the `Id` suffix (`<relation>Id` path variable → look up the `<Relation>`):

```java
var <relation> = featureService.readById(<relation>Id);   // resolve the association from the id
repository.save(new <Model>(<relation>, ...));
```

## Exceptions

- **Polymorphic associations** (a field referring to one of several entity types via a discriminator) keep an `Id`-suffixed name everywhere, since there's no single association type to traverse.
