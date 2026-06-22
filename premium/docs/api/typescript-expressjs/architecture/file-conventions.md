# File conventions

How small, reusable artifacts — constants, utility functions, types, interfaces, enums — are split into files and where they live in `src/`. These apply to anything that isn't a router, controller, service, repository, model, or DTO.

## Granularity

### Rule

**One export per file.** Each file holds exactly one of: one constant, one utility function, one type alias, one interface, one enum.

- `*.constant.ts` — one constant
- `*.util.ts` — one utility function
- `*.type.ts` — one type alias
- `*.interface.ts` — one interface
- `*.enum.ts` — one enum

Related artifacts of one kind may be grouped under a sub-folder, each in its own file. **No barrels** — except the strategy registry array, whose job is to be the one list (see [strategy-pattern.md](strategy-pattern.md)).

### Why

- A search for the symbol lands on the file that owns it, not a 200-line aggregate.
- Renaming or moving one artifact doesn't disturb unrelated neighbors.
- Skipping barrels keeps import paths explicit and avoids "import everything" churn.

## Placement

### Rule

Each kind of artifact lives in its own directory inside the feature that owns it; cross-cutting ones live under `src/shared/`.

| Kind | Directory | Filename suffix |
| --- | --- | --- |
| Constant | `constants/` | `.constant.ts` |
| Utility function | `utils/` | `.util.ts` |
| Type alias | `types/` | `.type.ts` |
| Interface | `types/` | `.interface.ts` |
| Enum | `enums/` | `.enum.ts` |
| Request/response DTO | `dto/` | `.dto.ts` |

The primary layer files stay at the feature root: `<feature>.router.ts`, `<feature>.controller.ts`, `<feature>.service.ts`, `<feature>.repository.ts` (see [module-structure.md](module-structure.md)).

## Naming

- Filename is kebab-case + the suffix (e.g. `retry-limit.constant.ts`); the slug describes the export's identity, not its kind.
- Constants SCREAMING_SNAKE_CASE; types/interfaces/enums PascalCase; functions camelCase.

## When to extract vs. when to inline

- A private helper used in a single file can stay there un-exported — the file still has one export.
- The moment a helper is duplicated or referenced from a sibling file, extract it to its own `*.util.ts`.
