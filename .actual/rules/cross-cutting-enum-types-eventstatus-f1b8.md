# Adopt Pydantic BaseModel for Input Validation in Service Boundaries: Enum Types Eventstatus

These rules are ALWAYS ACTIVE for all FastAPI router endpoints, MCP service models, agent state models, domain validation classes, and API request/response contracts within the monorepo's service boundaries.

### Rules

- **R-PYDANTIC-001** SHOULD: Enum types (EventStatus, PhotoStatus, PhotoQuality) SHOULD be used for fields with fixed value sets and SHOULD inherit from `str` and `enum.Enum`.
- **R-PYDANTIC-002** MUST: All API request/response models in services and adapters MUST inherit from `pydantic.BaseModel` with explicit type annotations.
- **R-PYDANTIC-003** MUST: Datetime fields MUST use `Field(default_factory=...)` with timezone-aware defaults (e.g., `datetime.now(timezone.utc)`).
- **R-PYDANTIC-004** MUST: Optional fields MUST have explicit `None` or `default_factory` values.
- **R-PYDANTIC-005** MUST: Mutable defaults (lists, dicts) MUST use `Field(default_factory=dict)` or `Field(default_factory=list)` to avoid shared state bugs.
- **R-PYDANTIC-006** MUST: Import `BaseModel` from `pydantic` and use type annotations from `typing` module (Optional, Dict, List, Any) for all field definitions.
- **R-PYDANTIC-007** MUST: Related models MUST be grouped in dedicated `models.py` files per service (e.g., `tlt/mcp_services/event_manager/models.py`).

### Verify

```bash
# Verify BaseModel inheritance across service models
grep -r 'class.*BaseModel' monorepo/tlt/mcp_services/*/models.py monorepo/tlt/services/tlt_service/*.py monorepo/tlt/agents/*/state/*.py | wc -l

# Verify Field(default_factory=...) usage for mutable defaults
grep -r 'Field(default_factory=' monorepo/tlt/mcp_services/*/models.py | grep -E '(dict|list|lambda)' | wc -l

# Verify EventCreate model inherits from BaseModel
python -c 'from pydantic import BaseModel; from tlt.mcp_services.event_manager.models import EventCreate; assert issubclass(EventCreate, BaseModel)'

# Verify enum types inherit from str and Enum
grep -r 'class.*EventStatus\|PhotoStatus\|PhotoQuality' monorepo/tlt/mcp_services/*/models.py | grep -E '\(str.*Enum\|Enum.*str\)'
```

**Accept when:**
- All API request/response models in services and adapters inherit from `pydantic.BaseModel` with explicit type annotations.
- Datetime fields use `Field(default_factory=...)` with timezone-aware defaults, and optional fields have explicit `None` or `default_factory` values.
- Grep commands confirm presence of `BaseModel` inheritance and `Field(default_factory=...)` patterns across at least 9 model files.
- Enum types (EventStatus, PhotoStatus, PhotoQuality) are defined as `class EnumName(str, Enum)` for JSON serialization compatibility.

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules MUST be checked before accepting changes to service models, API contracts, or domain validation classes. CI pipeline MUST fail if mypy detects missing type annotations or invalid BaseModel usage. Code review MUST block merge if API endpoints accept raw `Dict[str, Any]` without BaseModel wrapper.
</enforcement>