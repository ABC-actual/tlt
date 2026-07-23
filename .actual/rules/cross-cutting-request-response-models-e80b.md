# Adopt Pydantic BaseModel for Input Validation in Service Boundaries: Request Response Models

These rules are ALWAYS ACTIVE for all API request and response models, domain validation classes, and state management models across service boundaries, API contracts, and FastAPI router endpoints within the monorepo.

### Rules

- **R-PYDANTIC-001** MUST: All API request and response models MUST inherit from `pydantic.BaseModel` and define explicit field types with type annotations.
- **R-PYDANTIC-002** MUST: Use `Field(default_factory=dict)` or `Field(default_factory=list)` for mutable defaults to avoid shared state bugs across instances.
- **R-PYDANTIC-003** MUST: For datetime fields requiring timezone awareness, use `Field(default_factory=lambda: datetime.now(timezone.utc))` rather than `default=datetime.now()`.
- **R-PYDANTIC-004** MUST: Define enums as `class EventStatus(str, Enum)` to ensure JSON serialization compatibility and string comparison support.
- **R-PYDANTIC-005** SHOULD: Group related models in dedicated `models.py` files per service (e.g., `tlt/mcp_services/event_manager/models.py`) for clear ownership and imports.
- **R-PYDANTIC-006** SHOULD: Use Field-level constraints (ge, le, default_factory) for declarative validation that is self-documenting and generates clear error messages.
- **R-PYDANTIC-007** MAY: Use ForwardRef for circular dependencies and implement lazy validation for deep structures in complex nested models.

### Verify

```bash
# Verify BaseModel inheritance across service models
grep -r 'class.*BaseModel' monorepo/tlt/mcp_services/*/models.py monorepo/tlt/services/tlt_service/*.py monorepo/tlt/agents/*/state/*.py | wc -l

# Verify Field(default_factory=...) patterns for mutable defaults
grep -r 'Field(default_factory=' monorepo/tlt/mcp_services/*/models.py | grep -E '(dict|list|lambda)' | wc -l

# Verify BaseModel is properly imported and used
python -c 'from pydantic import BaseModel; from tlt.mcp_services.event_manager.models import EventCreate; assert issubclass(EventCreate, BaseModel)'

# Run mypy type checking on all model files
mypy monorepo/tlt/mcp_services/*/models.py monorepo/tlt/services/tlt_service/*.py monorepo/tlt/agents/*/state/*.py

# Run pytest to verify ValidationError is raised for invalid data
pytest -v tests/ -k "validation" --tb=short
```

**Accept when:**
- All API request/response models in services and adapters inherit from `pydantic.BaseModel` with explicit type annotations.
- Datetime fields use `Field(default_factory=...)` with timezone-aware defaults, and optional fields have explicit `None` or `default_factory` values.
- Grep commands confirm presence of BaseModel inheritance and `Field(default_factory=...)` patterns across at least 9 model files.
- mypy type checking passes with no missing type annotation errors on all model files.
- pytest validation tests pass, confirming `ValidationError` is raised for invalid input data.
- Code review checklist verification confirms new API endpoints use Pydantic models for request/response.

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for code review and CI/CD pipeline enforcement. Violations result in CI build failure and code review block until remediated.
</enforcement>