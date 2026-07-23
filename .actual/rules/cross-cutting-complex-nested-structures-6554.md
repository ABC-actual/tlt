# Adopt Pydantic BaseModel for Input Validation in Service Boundaries: Complex Nested Structures

These rules are ALWAYS ACTIVE for all FastAPI router endpoints, MCP service models, agent state models, domain validation classes, and API request/response contracts within the monorepo.

### Rules

- **R-PYDANTIC-001** SHOULD: Complex nested structures SHOULD be modeled as separate BaseModel classes rather than raw Dict[str, Any] when structure is known.

### Verify

```bash
# Verify BaseModel inheritance across service models
grep -r 'class.*BaseModel' monorepo/tlt/mcp_services/*/models.py monorepo/tlt/services/tlt_service/*.py monorepo/tlt/agents/*/state/*.py | wc -l

# Verify Field(default_factory=...) patterns for mutable defaults
grep -r 'Field(default_factory=' monorepo/tlt/mcp_services/*/models.py | grep -E '(dict|list|lambda)' | wc -l

# Verify EventCreate model inherits from BaseModel
python -c 'from pydantic import BaseModel; from tlt.mcp_services.event_manager.models import EventCreate; assert issubclass(EventCreate, BaseModel)'
```

**Accept when:**
- All API request/response models in services and adapters inherit from pydantic.BaseModel with explicit type annotations.
- Datetime fields use Field(default_factory=...) with timezone-aware defaults, and optional fields have explicit None or default_factory values.
- Grep commands confirm presence of BaseModel inheritance and Field(default_factory=...) patterns across at least 9 model files.
- mypy type checking passes with no missing type annotations or invalid BaseModel usage.
- pytest tests instantiate models with invalid data and assert ValidationError is raised.

<enforcement>
Claude Code MUST NOT skip or defer verification. Pre-commit hooks and CI pipeline enforce BaseModel usage via mypy type checking and pytest validation tests. Code review blocks merge if API endpoints accept raw Dict[str, Any] without BaseModel wrapper. Runtime validation errors return 422 Unprocessable Entity with detailed field-level error messages.
</enforcement>