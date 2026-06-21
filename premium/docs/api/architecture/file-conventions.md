# File conventions

How small, reusable artifacts — constants, utility functions, types, interfaces, enums — are split into files and where those files live in `src/`. These rules apply to anything that isn't a service, controller, model, DTO, strategy, or other primary domain artifact.

## Granularity

### Rule

**One export per file.** Each file holds exactly one of: one constant, one utility function, one type alias, one interface, one enum.

Concretely, every file in the list below contains exactly one top-level export:

- `*.constant.ts` — one constant
- `*.util.ts` — one utility function
- `*.type.ts` — one type alias
- `*.interface.ts` — one interface
- `*.enum.ts` — one enum

Multiple highly-related artifacts of the same kind may be grouped under a sub-folder, with each in its own file. No barrel `index.ts`.

### Why

- A grep for the symbol lands on the file that owns it, not on a 200-line aggregate.
- Renaming, deleting, or moving a single artifact doesn't touch unrelated neighbors.
- Skipping barrels keeps import paths explicit and avoids accidental "import everything" churn when one item in the barrel changes.
- It removes the constant judgment call about "should this go in its own file or be tacked on to the existing one" — the answer is always "its own file."

### Counter-examples (do not do this)

```ts
// BAD: <action>.response.ts holding both a type and an interface
export type <Name>Status = 'pending' | 'ready';
export interface <Action>Response extends ResponseBase {
    status?: <Name>Status;
    token?: string;
}
```

Split into two files:

```
<module>/types/<name>-status.type.ts               # one type
<module>/types/response/<action>.response.ts        # one interface,
                                                    # imports the type
```

```ts
// BAD: <module>.util.ts holding two unrelated utils
export function <fnA>(input: <In>): <Out> { /* … */ }
export function <fnB>(a: number, b: number): number { /* … */ }
```

Split into two files: `utils/<fn-a>.util.ts` and `utils/<fn-b>.util.ts`.

A duplicated helper function across two service files is NOT a reason to inline it in both — extract it into its own `*.util.ts` and import it from both.

### How to apply

```
src/<module>/
  utils/
    <fn-a>.util.ts                    # one function: <fnA>
    <fn-b>.util.ts                    # one function: <fnB>
    <group>/
      <fn-c>.util.ts                  # related-but-separate utils
      <fn-d>.util.ts                  # grouped under <group>/, no barrel
  constants/
    <name>.constant.ts                # one constant: <NAME>
    public-<model>-fields.constant.ts # one constant: PUBLIC_<MODEL>_FIELDS
  enums/
    <enum>.enum.ts                    # one enum: <Enum>
  types/
    <name>.interface.ts               # one interface: <Name>
    <name>.type.ts                    # one type: <Name>
```

## Placement

### Rule

Each kind of artifact lives in its own dedicated directory inside the module that owns them. Never declare them as class properties (`private readonly`) on a service.

| Kind | Directory | Filename suffix |
| --- | --- | --- |
| Constant | `constants/` | `.constant.ts` |
| Utility function | `utils/` | `.util.ts` |
| Type alias | `types/` | `.type.ts` |
| Interface | `types/` | `.interface.ts` |
| Enum | `enums/` | `.enum.ts` |

### Why

- Constants and utils defined inline in a class body are hidden among business logic and hard to discover.
- A dedicated directory makes them easy to find, reuse across files in the module, and update in one place.
- Top-level exported constants and functions are simpler than class properties — no `this.` prefix, importable by other files when needed.
- A predictable layout means a contributor can find any artifact in seconds without grepping.

### How to apply

```
src/<module>/
  constants/
    <name>.constant.ts
  utils/
    <name>.util.ts
  enums/
    <enum>.enum.ts
  types/
    <name>.interface.ts
    <name>.type.ts
  <module>.service.ts
  <module>.module.ts
```

## Naming

- Filename is kebab-case + the suffix above (e.g. `<name>.constant.ts`).
- The filename slug describes the export's identity, NOT its kind. `<NAME>` lives in `<name>.constant.ts`, not `<name>-constant.constant.ts` — the `.constant.ts` suffix already signals what it is.
- Constants in SCREAMING_SNAKE_CASE; types/interfaces/enums in PascalCase; utils in camelCase.

## When to extract vs. when to inline

The rule is *one export per file*, not *every helper must be exported*. Two small rules of thumb:

- If a helper function is used inside a single file and is purely a private implementation detail, it can stay inside that file — but it must NOT be exported. The file still has exactly one export.
- The moment a helper is duplicated across two files, or needs to be referenced from a sibling file, extract it to its own `*.util.ts`.

## Exceptions

- Test helpers, fixtures, factories, and maintenance scripts have their own layouts documented in [test-design.md](../testing/test-design.md).
- DTOs, models, services, controllers, modules, strategies — these are primary domain artifacts with their own conventions and are not covered by this doc.
- A type that is *meaningless* without its sibling (e.g. a discriminator literal-union that only one interface ever uses) is the only acceptable case for two exports in one file. When in doubt, split.
