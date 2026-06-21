# Database models

Conventions for how data models are declared, named, and exposed through the API. The goal is one stable shape per concept across model, service, DTO, and wire — so a field can be renamed in one obvious place rather than grep-hunted across layers. These rules are independent of which persistence library you use; they constrain naming and serialization, not the data layer itself.

## Foreign key naming

### Rule

Two names per foreign key, by layer:

- **Model field, service code, document type**: `<relation>`. Names the related entity so relation-loading reads naturally (`<relation>` is the thing you're pointing at).
- **Wire (response JSON, request DTOs, URL params)**: `<relation>Id`. Accurately describes a string id.

The wire never sees a bare `<relation>` key for a foreign key.

## Relation declaration

### Rule

Declare the relation/reference on the model (however your data layer expresses one) so the relation can be eager-loaded when a service legitimately needs it (see [module-model-ownership.md](module-model-ownership.md#eager-loading-a-declared-relation)).

```ts
// conceptual shape — declare <relation> as a reference to <Relation>
<relation>: reference(to: '<Relation>', required: true)
```

## Enum fields

### Rule

When a model field is constrained to enum values, source the allowed list from the TypeScript enum via `Object.values(<Enum>)`. Never hardcode the string list inline.

```ts
// ✅
import { <Enum> } from 'src/<module>/enums/<enum>.enum';

<field>: { type: String, enum: Object.values(<Enum>), required: true }

// ❌ hardcoded list drifts the moment the enum changes
<field>: { type: String, enum: ['alpha', 'beta', 'gamma'], required: true }
```

The enum is the single source of truth — the model field, the DTO validators, and the strategy keys all derive from it.

## Document type — foreign-key typing

### Rule

Type foreign keys as `string`. The stored value may be a raw id (unloaded) or a full related record (loaded), but treat them as string ids in your type and let the data layer's id-stringification handle it:

```ts
export interface <Model>Document extends <BaseDocument> {
    id: string;
    <relation>: string;
    ...
}
```

## Serialization transform — required on every model with foreign keys

### Rule

Each model defines a serialization transform — the hook your data layer runs when a record is converted to its external JSON form — that does two things on output:

1. **Collapse loaded relations to ids.** Even if a service eager-loaded `<relation>` for internal use, the response only carries the string id. The frontend never sees a nested record.
2. **Rename the key** from `<relation>` to `<relation>Id` — the wire convention.

```ts
function serialize(record): wireShape {
    const v = record.<relation>;
    if (v !== undefined) {
        record.<relation>Id = (v && typeof v === 'object' && 'id' in v) ? String(v.id) : v;
        delete record.<relation>;
    }
    return record;
}
```

Repeat per foreign key on the model.

## DTOs and URL route params

### Rule

Always `<relation>Id`. They're part of the external API surface, named to match what clients receive in responses.

```ts
export class <Action>Dto {
    readonly <relation>Id!: string;
}

@Get('<route>/:<relation>Id')
async <handler>(@Param('<relation>Id') <relation>Id: string) { ... }
```

## Internal service code

### Rule

Inside services, queries and writes use the model field name (`<relation>`):

```ts
await this.db.<Model>.findOne({ <relation>: <relation>Id });
await this.db.<Model>.create({ <relation>: <relation>Id, ... });
await this.db.<Model>.find({ <relation>: <relation>Id });
```

Local variable and parameter names that hold an id (e.g. `<relation>Id: string` from a token or a controller param) keep the `Id` suffix — the rule is about model-facing field references, not every string identifier.

## Exceptions

**Polymorphic foreign keys.** When a foreign key can refer to one of several models depending on a discriminator field, the target model isn't a single fixed name, so neither the `<relation>` field convention nor relation-loading apply cleanly. Such fields keep their original `Id`-suffixed name everywhere — model, service, DTO, response.

## Adding a new model with foreign keys — checklist

1. Model: name foreign key fields `<relation>`, declare the reference to `<Relation>`.
2. Indexes: reference the new key (`{ <relation>: 1, ... }`).
3. Serialization transform: collapse loaded → id, rename `<relation>` → `<relation>Id`.
4. Document type: `<relation>: string`.
5. DTOs and route params: `<relation>Id`.
6. Service queries: `{ <relation>: ... }`.
7. Enum-constrained fields: `enum: Object.values(<Enum>)`.
8. If you query or write to other models by the foreign key (cascade hooks, cross-service reads), match the model field name (`<relation>`).
