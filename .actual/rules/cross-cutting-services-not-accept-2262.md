# Adopt Pydantic BaseModel for Input Validation in Service Boundaries: Services Not Accept

These rules are ALWAYS ACTIVE for all FastAPI router endpoints, MCP service models, agent state models, domain validation classes, and API request/response contracts across the monorepo.

### Rules

- **R-PYDANTIC-001** MUST_NOT: Services MUST NOT accept unvalidated `Dict[str, Any]` at API boundaries without wrapping in a BaseModel that defines expected structure.
- **R-PYDANTIC-002** MUST: All API request/response models in services and adapters inherit from `pydantic.BaseModel` with explicit type annotations.
- **R-PYDANTIC-003** MUST: Datetime fields use `Field(default_factory=...)` with timezone-aware defaults; optional fields have explicit `None` or `default_factory` values.
- **R-PYDANTIC-004** MUST: Use `Field(default_factory=dict)` or `Field(default_factory=list)` for mutable defaults to avoid shared state bugs across instances.
- **R-PYDANTIC-005** SHOULD: Define enums as `class EventStatus(str, Enum)` to ensure JSON serialization compatibility and string comparison support.
- **R-PYDANTIC-006** SHOULD: Group related models in dedicated `models.py` files per service for clear ownership and imports.

### Verify

```bash
# Count BaseModel class definitions across service models
grep -r 'class.*BaseModel' monorepo/tlt/mcp_services/*/models.py monorepo/tlt/services/tlt_service/*.py monorepo/tlt/agents/*/state/*.py | wc -l

# Count Field(default_factory=...) patterns for mutable defaults
grep -r 'Field(default_factory=' monorepo/tlt/mcp_services/*/models.py | grep -E '(dict|list|lambda)' | wc -l

# Verify BaseModel inheritance in event_manager models
python -c 'from pydantic import BaseModel; from tlt.mcp_services.event_manager.models import EventCreate; assert issubclass(EventCreate, BaseModel)'

# Check for unvalidated Dict[str, Any] at API boundaries
grep -r 'def.*Dict\[str, Any\]' monorepo/tlt/services/tlt_service/*.py monorepo/tlt/adapters/discord_adapter/*.py || echo 'No unvalidated Dict[str, Any] found'
```

**Accept when:**
- All API request/response models in services and adapters inherit from `pydantic.BaseModel` with explicit type annotations.
- Datetime fields use `Field(default_factory=...)` with timezone-aware defaults, and optional fields have explicit `None` or `default_factory` values.
- Grep commands confirm presence of BaseModel inheritance and `Field(default_factory=...)` patterns across at least 9 model files.
- No unvalidated `Dict[str, Any]` parameters exist at API boundaries without BaseModel wrapping.
- Pre-commit hooks and CI pipeline enforce mypy type checking and pytest validation error tests.

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for code review approval. Violations must be caught by pre-commit hooks, CI pipeline mypy checks, and code review checklist verification before merge.
</enforcement>