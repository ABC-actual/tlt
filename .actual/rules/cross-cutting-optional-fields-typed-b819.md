# Adopt Pydantic BaseModel for Input Validation in Service Boundaries: Optional Fields Typed

These rules are ALWAYS ACTIVE for all FastAPI router endpoints, MCP service models, agent state models, domain validation classes, and API request/response contracts within the monorepo.

### Rules

- **R-PYDANTIC-001** MUST: Optional fields MUST be typed as `Optional[T]` and MUST provide explicit default values using `None` or `Field(default_factory=...)`.
- **R-PYDANTIC-002** MUST: All API request/response models in services and adapters inherit from `pydantic.BaseModel` with explicit type annotations.
- **R-PYDANTIC-003** MUST: Datetime fields use `Field(default_factory=...)` with timezone-aware defaults (e.g., `datetime.now(timezone.utc)`).
- **R-PYDANTIC-004** MUST: Mutable defaults (lists, dicts) use `Field(default_factory=dict)` or `Field(default_factory=list)` to avoid shared state bugs.
- **R-PYDANTIC-005** SHOULD: Enums be defined as `class EventStatus(str, Enum)` to ensure JSON serialization compatibility and string comparison support.
- **R-PYDANTIC-006** SHOULD: Related models be grouped in dedicated `models.py` files per service for clear ownership and imports.

### Verify

```bash
# Count BaseModel inheritance across service and agent models
grep -r 'class.*BaseModel' monorepo/tlt/mcp_services/*/models.py monorepo/tlt/services/tlt_service/*.py monorepo/tlt/agents/*/state/*.py | wc -l

# Count Field(default_factory=...) patterns for mutable defaults
grep -r 'Field(default_factory=' monorepo/tlt/mcp_services/*/models.py | grep -E '(dict|list|lambda)' | wc -l

# Verify BaseModel import and usage in event_manager models
python -c 'from pydantic import BaseModel; from tlt.mcp_services.event_manager.models import EventCreate; assert issubclass(EventCreate, BaseModel)'

# Check for Optional type annotations on optional fields
grep -r 'Optional\[' monorepo/tlt/mcp_services/*/models.py monorepo/tlt/services/tlt_service/*.py | wc -l
```

**Accept when:**
- All API request/response models in services and adapters inherit from `pydantic.BaseModel` with explicit type annotations.
- Datetime fields use `Field(default_factory=...)` with timezone-aware defaults, and optional fields have explicit `None` or `default_factory` values.
- Grep commands confirm presence of BaseModel inheritance and `Field(default_factory=...)` patterns across at least 9 model files.
- Mypy type checking passes with no missing type annotations or invalid BaseModel usage.
- CI pipeline pytest tests instantiate models with invalid data and assert `ValidationError` is raised.

<enforcement>
Claude Code MUST NOT skip or defer verification. Pre-commit hooks and CI pipeline MUST enforce BaseModel usage, type annotations, and Field patterns. Code review MUST block merges of API endpoints accepting raw `Dict[str, Any]` without BaseModel wrapper. Runtime validation errors MUST return 422 Unprocessable Entity with detailed field-level error messages.
</enforcement>