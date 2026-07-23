# Adopt Pydantic BaseModel for Input Validation in Service Boundaries: Models Include Metadata

These rules are ALWAYS ACTIVE for all FastAPI router endpoints, MCP service models, agent state models, domain validation classes, and API request/response contracts within the monorepo.

### Rules

- **R-PYDANTIC-001** MUST: All API request/response models in services and adapters inherit from `pydantic.BaseModel` with explicit type annotations.
- **R-PYDANTIC-002** MUST: Use `Field(default_factory=dict)` for mutable defaults (lists, dicts) to avoid shared state bugs across instances.
- **R-PYDANTIC-003** MUST: Datetime fields requiring timezone awareness use `Field(default_factory=lambda: datetime.now(timezone.utc))` rather than `default=datetime.now()`.
- **R-PYDANTIC-004** MUST: Define enums as `class EventStatus(str, Enum)` to ensure JSON serialization compatibility and string comparison support.
- **R-PYDANTIC-005** SHOULD: Group related models in dedicated `models.py` files per service (e.g., `tlt/mcp_services/event_manager/models.py`) for clear ownership and imports.
- **R-PYDANTIC-006** MAY: Models MAY include metadata fields as `Dict[str, Any]` with `Field(default_factory=dict)` for extensibility when structure is truly dynamic.
- **R-PYDANTIC-007** MUST: Import `BaseModel` from `pydantic` and use type annotations from `typing` module (`Optional`, `Dict`, `List`, `Any`) for all field definitions.

### Verify

```bash
# Verify BaseModel inheritance across model files
grep -r 'class.*BaseModel' monorepo/tlt/mcp_services/*/models.py monorepo/tlt/services/tlt_service/*.py monorepo/tlt/agents/*/state/*.py | wc -l

# Verify Field(default_factory=...) patterns for mutable defaults
grep -r 'Field(default_factory=' monorepo/tlt/mcp_services/*/models.py | grep -E '(dict|list|lambda)' | wc -l

# Verify EventCreate model is a BaseModel subclass
python -c 'from pydantic import BaseModel; from tlt.mcp_services.event_manager.models import EventCreate; assert issubclass(EventCreate, BaseModel)'

# Run mypy type checking on all model files
mypy monorepo/tlt/mcp_services/*/models.py monorepo/tlt/services/tlt_service/*.py monorepo/tlt/agents/*/state/*.py

# Run pytest to verify ValidationError is raised for invalid data
pytest monorepo/tests/ -k "validation" -v
```

**Accept when:**
- All API request/response models in services and adapters inherit from `pydantic.BaseModel` with explicit type annotations.
- Datetime fields use `Field(default_factory=...)` with timezone-aware defaults, and optional fields have explicit `None` or `default_factory` values.
- Grep commands confirm presence of `BaseModel` inheritance and `Field(default_factory=...)` patterns across at least 9 model files.
- Mypy type checking passes with no errors on all model files.
- Pytest validation tests pass, confirming `ValidationError` is raised for invalid input data.
- Code review checklist verifies that new API endpoints use Pydantic models for request/response.

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules MUST be enforced via pre-commit hooks (mypy type checking), CI pipeline (pytest validation tests), and code review checklist. Violations result in CI build failure or merge block.
</enforcement>