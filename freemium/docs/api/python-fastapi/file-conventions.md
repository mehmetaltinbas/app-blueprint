# File conventions

How modules are organized in a FastAPI codebase. Each feature is a package; each kind of artifact has its own sub-package.

## One artifact per module

### Rule

Each module file holds **one primary public artifact** — one Pydantic schema, one service, one router, one enum, one constant group, one utility function. Don't pile unrelated classes and functions into a single `models.py`/`utils.py` grab-bag.

```
app/<feature>/
  routers/<feature>.py            # one APIRouter for the feature
  services/<name>_service.py      # one service
  schemas/<name>.py               # one Pydantic schema (request/response)
  enums/<name>.py                 # one Enum
  constants/<name>.py             # one constant (or one cohesive group)
  utils/<name>.py                 # one utility function
```

### Why

- A symbol search lands on the module that owns it, not a 300-line `models.py`.
- Renaming or moving one artifact doesn't disturb unrelated neighbors.
- It removes the "where does this go" judgment call — its own module, every time.

## Keep `__init__.py` minimal — the Python "no-barrel" rule

### Rule

`__init__.py` files stay (near-)empty. Do **not** turn them into re-export barrels (`from .x import *`) that import the whole package on first touch.

### Why

- Re-export barrels create import cycles and hidden "import everything" costs, the same churn a TypeScript `index.ts` barrel causes.
- Explicit module paths document where a symbol actually lives.

## Imports

### Rule

Use **absolute imports from the application root package**, never relative `..` hops.

```python
# ✅
from app.<feature>.services.<name>_service import <fn>
# ❌
from ..services.<name>_service import <fn>
```

## Naming

- **Modules/packages**: `snake_case` (`payment_method.py`, `services/`).
- **Classes** (schemas, enums, services-as-classes): `PascalCase`.
- **Functions/variables**: `snake_case`.
- **Constants**: `SCREAMING_SNAKE_CASE`.
- The filename describes the artifact's identity, not its kind (`retry_policy.py`, not `retry_policy_constant.py`).

## Exceptions

- A tiny enum and the schema that is meaningless without it may share a module. When in doubt, split.
- Framework entrypoints (`main.py`, `app/__init__` wiring) are infrastructure, not feature artifacts.
