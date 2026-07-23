# Adopt Pydantic BaseModel for Input Validation in Service Boundaries: Domain Validation Models

These rules are ALWAYS ACTIVE for all FastAPI router endpoints, MCP service models, agent state models, domain validation classes, and API request/response contracts within the monorepo's service boundaries.

### Rules

- **R-PYDANTIC-001** MUST: Domain validation models (EventCreate, RSVPCreate, PhotoSubmission, etc.) MUST use Pydantic BaseModel with Field() for constraints, defaults, and metadata.
- **R-PYDANTIC-002** MUST: All API request/response models in services and adapters inherit from pydantic.BaseModel with explicit type annotations.
- **R-PYDANTIC-003** MUST: Datetime fields use Field(default_factory=...) with timezone-aware defaults (e.g., `datetime.now(timezone.utc)`).
- **R-PYDANTIC-004** MUST: Optional fields have explicit None or default_factory values; mutable defaults (lists, dicts) use Field(default_factory=dict) or Field(default_factory=list) to avoid shared state bugs.
- **R-PYDANTIC-005** MUST: Enums are defined as class EventStatus(str, Enum) to ensure JSON serialization compatibility and string comparison support.
- **R-PYDANTIC-006** SHOULD: Group related models in dedicated models.py files per service (e.g., tlt/mcp_services/event_manager/models.py) for clear ownership and imports.
- **R-PYDANTIC-007** SHOULD: Use Field-level constraints (ge, le, min_length, max_length) for declarative validation that is self-documenting and generates clear error messages.
- **R-PYDANTIC-008** MAY: Complex validation logic (cross-field dependencies, async validation) may use custom validators when Field constraints are insufficient.

### Verify

```bash
# Count BaseModel inheritance across model files
grep -r 'class.*BaseModel' monorepo/tlt/mcp_services/*/models.py monorepo/tlt/services/tlt_service/*.py monorepo/tlt/agents/*/state/*.py | wc -l

# Verify Field(default_factory=...) usage for mutable defaults
grep -r 'Field(default_factory=' monorepo/tlt/mcp_services/*/models.py | grep -E '(dict|list|lambda)' | wc -l

# Test that EventCreate is a BaseModel subclass
python -c 'from pydantic import BaseModel; from tlt.mcp_services.event_manager.models import EventCreate; assert issubclass(EventCreate, BaseModel)'
```

**Accept when:**
- All API request/response models in services and adapters inherit from pydantic.BaseModel with explicit type annotations.
- Datetime fields use Field(default_factory=...) with timezone-aware defaults, and optional fields have explicit None or default_factory values.
- Grep commands confirm presence of BaseModel inheritance and Field(default_factory=...) patterns across at least 9 model files.
- mypy type checking passes with no missing type annotations or invalid BaseModel usage.
- pytest tests instantiate models with invalid data and assert ValidationError is raised.
- New API endpoints use Pydantic models for request/response (verified in code review).

<enforcement>
Claude Code MUST NOT skip or defer verification. Pre-commit hooks run mypy type checking. CI pipeline includes pytest validation tests. Code review checklist requires Pydantic model verification. Violations cause CI build failure or merge block. Exceptions require architecture review with EXC-001 reference and migration plan.
</enforcement>