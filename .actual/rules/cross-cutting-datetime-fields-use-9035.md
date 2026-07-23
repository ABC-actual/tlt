# Adopt Pydantic BaseModel for Input Validation in Service Boundaries: Datetime Fields Use

These rules are ALWAYS ACTIVE for all FastAPI router endpoints, MCP service models, agent state models, domain validation classes, and API request/response contracts within the monorepo.

### Rules

- **R-PYDANTIC-001** MUST: Datetime fields MUST use datetime type annotations and MUST provide timezone-aware defaults using `Field(default_factory=lambda: datetime.now(timezone.utc))`.
- **R-PYDANTIC-002** MUST: All API request/response models in services and adapters MUST inherit from `pydantic.BaseModel` with explicit type annotations.
- **R-PYDANTIC-003** MUST: Mutable default values (lists, dicts) MUST use `Field(default_factory=...)` to avoid shared state bugs across instances.
- **R-PYDANTIC-004** MUST: Enum fields MUST be defined as `class EnumName(str, Enum)` to ensure JSON serialization compatibility and string comparison support.
- **R-PYDANTIC-005** SHOULD: Optional fields SHOULD have explicit `None` or `default_factory` values rather than implicit defaults.
- **R-PYDANTIC-006** SHOULD: Related models SHOULD be grouped in dedicated `models.py` files per service for clear ownership and imports.

### Verify

```bash
# Verify BaseModel inheritance across service models
grep -r 'class.*BaseModel' monorepo/tlt/mcp_services/*/models.py monorepo/tlt/services/tlt_service/*.py monorepo/tlt/agents/*/state/*.py | wc -l

# Verify Field(default_factory=...) patterns for mutable defaults
grep -r 'Field(default_factory=' monorepo/tlt/mcp_services/*/models.py | grep -E '(dict|list|lambda)' | wc -l

# Verify BaseModel import and usage
python -c 'from pydantic import BaseModel; from tlt.mcp_services.event_manager.models import EventCreate; assert issubclass(EventCreate, BaseModel)'

# Verify timezone-aware datetime defaults
grep -r 'datetime.now(timezone.utc)' monorepo/tlt/mcp_services/*/models.py monorepo/tlt/services/tlt_service/*.py | wc -l

# Run mypy type checking on all model files
mypy monorepo/tlt/mcp_services/*/models.py monorepo/tlt/services/tlt_service/*.py monorepo/tlt/agents/*/state/*.py
```

**Accept when:**
- All API request/response models in services and adapters inherit from `pydantic.BaseModel` with explicit type annotations.
- Datetime fields use `Field(default_factory=...)` with timezone-aware defaults, and optional fields have explicit `None` or `default_factory` values.
- Grep commands confirm presence of BaseModel inheritance and `Field(default_factory=...)` patterns across at least 9 model files.
- Mypy type checking passes with no missing type annotation errors on all model files.
- CI pipeline includes pytest tests that instantiate models with invalid data and assert `ValidationError` is raised.
- New API endpoints use Pydantic models for request/response validation.

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for code review approval. Violations result in CI build failure and code review block until remediated.
</enforcement>