# Adopt Pydantic BaseModel for Input Validation in Service Boundaries: Numeric Constraints Min

These rules are ALWAYS ACTIVE for all FastAPI router endpoints, MCP service models, agent state models, domain validation classes, and API request/response contracts within the monorepo's service boundaries.

### Rules

- **R-PYDANTIC-001** MUST: Numeric constraints (min, max, ranges) MUST be enforced using `Field(ge=..., le=..., gt=..., lt=...)` rather than manual validation.

### Verify

```bash
# Verify BaseModel inheritance across service models
grep -r 'class.*BaseModel' monorepo/tlt/mcp_services/*/models.py monorepo/tlt/services/tlt_service/*.py monorepo/tlt/agents/*/state/*.py | wc -l

# Verify Field(default_factory=...) patterns for mutable defaults
grep -r 'Field(default_factory=' monorepo/tlt/mcp_services/*/models.py | grep -E '(dict|list|lambda)' | wc -l

# Verify EventCreate model inherits from BaseModel
python -c 'from pydantic import BaseModel; from tlt.mcp_services.event_manager.models import EventCreate; assert issubclass(EventCreate, BaseModel)'

# Verify numeric constraints use Field() syntax
grep -r 'Field(ge=\|Field(le=\|Field(gt=\|Field(lt=' monorepo/tlt/mcp_services/*/models.py monorepo/tlt/services/tlt_service/*.py | wc -l
```

**Accept when:**
- All API request/response models in services and adapters inherit from `pydantic.BaseModel` with explicit type annotations.
- Numeric constraint fields use `Field(ge=..., le=..., gt=..., lt=...)` syntax rather than manual validation logic.
- Datetime fields use `Field(default_factory=...)` with timezone-aware defaults, and optional fields have explicit `None` or `default_factory` values.
- Grep commands confirm presence of BaseModel inheritance and Field constraint patterns across at least 9 model files.
- CI pipeline pytest tests instantiate models with invalid numeric data and assert `ValidationError` is raised.
- Code review checklist verifies new API endpoints use Pydantic models with numeric constraints for request/response.

<enforcement>
Claude Code MUST NOT skip or defer verification. Pre-commit hooks and CI pipeline MUST enforce mypy type checking and pytest validation tests. Code review MUST block merge if numeric constraints are implemented via manual validation instead of Field() syntax. Violation handling: CI build fails if numeric constraints lack Field() declarations; runtime validation errors return 422 Unprocessable Entity with field-level error details.
</enforcement>