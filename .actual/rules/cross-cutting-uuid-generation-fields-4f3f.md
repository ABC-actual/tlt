# Adopt Pydantic BaseModel for Input Validation in Service Boundaries: Uuid Generation Fields

These rules are ALWAYS ACTIVE for all FastAPI router endpoints, MCP service models, agent state models, domain validation classes, and API request/response contracts within the monorepo's service boundaries.

### Rules

- **R-UUID-001** MUST: UUID generation for ID fields MUST use `Field(default_factory=lambda: str(uuid.uuid4()))` to ensure unique identifiers.
- **R-UUID-002** MUST: All API request/response models in services and adapters inherit from `pydantic.BaseModel` with explicit type annotations.
- **R-UUID-003** MUST: Datetime fields use `Field(default_factory=...)` with timezone-aware defaults (e.g., `datetime.now(timezone.utc)`).
- **R-UUID-004** MUST: Optional fields have explicit `None` or `default_factory` values; do not rely on implicit defaults.
- **R-UUID-005** MUST: Mutable defaults (lists, dicts) use `Field(default_factory=dict)` or `Field(default_factory=list)` to avoid shared state bugs.
- **R-UUID-006** SHOULD: Define enums as `class EventStatus(str, Enum)` to ensure JSON serialization compatibility and string comparison support.
- **R-UUID-007** SHOULD: Group related models in dedicated `models.py` files per service for clear ownership and imports.

### Verify

```bash
# Verify BaseModel inheritance across service models
grep -r 'class.*BaseModel' monorepo/tlt/mcp_services/*/models.py monorepo/tlt/services/tlt_service/*.py monorepo/tlt/agents/*/state/*.py | wc -l

# Verify Field(default_factory=...) patterns for UUID and mutable defaults
grep -r 'Field(default_factory=' monorepo/tlt/mcp_services/*/models.py | grep -E '(dict|list|lambda|uuid)' | wc -l

# Verify BaseModel import and usage in event_manager models
python -c 'from pydantic import BaseModel; from tlt.mcp_services.event_manager.models import EventCreate; assert issubclass(EventCreate, BaseModel)'

# Verify no raw Dict[str, Any] in API endpoints without BaseModel wrapper
grep -r 'def.*->.*Dict\[str, Any\]' monorepo/tlt/services/tlt_service/*.py monorepo/tlt/adapters/discord_adapter/*.py | wc -l
```

**Accept when:**
- All API request/response models in services and adapters inherit from `pydantic.BaseModel` with explicit type annotations.
- UUID fields use `Field(default_factory=lambda: str(uuid.uuid4()))` pattern.
- Datetime fields use `Field(default_factory=...)` with timezone-aware defaults, and optional fields have explicit `None` or `default_factory` values.
- Grep commands confirm presence of BaseModel inheritance and `Field(default_factory=...)` patterns across at least 9 model files.
- Pre-commit hooks run mypy type checking and confirm no missing type annotations or invalid BaseModel usage.
- CI pipeline includes pytest tests that instantiate models with invalid data and assert `ValidationError` is raised.

<enforcement>
Claude Code MUST NOT skip or defer verification. All UUID generation fields MUST use the prescribed `Field(default_factory=lambda: str(uuid.uuid4()))` pattern. Type annotations MUST be explicit. Violations block CI builds and code review merges.
</enforcement>