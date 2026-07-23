# Standardize Pydantic BaseModel for Domain Validation in FastAPI Endpoints: Validation Models Include

These rules are ALWAYS ACTIVE for all FastAPI endpoint implementations requiring request/response validation across tlt_service and adapter modules.

### Rules

- **R-VAL-001** MUST: All FastAPI router endpoints define request body validation using Pydantic BaseModel subclasses.
- **R-VAL-002** MUST: All FastAPI router endpoints declare response_model parameter in router decorators (@router.post, @router.get, @router.put, @router.patch, @router.delete).
- **R-VAL-003** MUST: Validation models inherit from pydantic.BaseModel and are defined immediately before or after router definition for clarity.
- **R-VAL-004** MUST: Response serialization for all HTTP methods uses List[ModelClass] type hints for collection-based responses to ensure proper validation of collection items.
- **R-VAL-005** SHOULD: Use FastAPI's Body(..., description='...') for request parameters to enhance OpenAPI documentation.
- **R-VAL-006** SHOULD: Leverage Pydantic's Field() for additional validation constraints (min_length, max_length, regex patterns).
- **R-VAL-007** SHOULD: Include docstrings in BaseModel classes to populate OpenAPI schema descriptions automatically.
- **R-VAL-008** MAY: Validation models MAY include optional fields with default values or Optional type hints for backward compatibility.

### Verify

```bash
# Count BaseModel subclasses across service and adapter modules
grep -r 'class.*BaseModel' monorepo/tlt/services monorepo/tlt/adapters --include='*.py' | wc -l

# Verify response_model parameter usage in router decorators
grep -r '@router\.(post|get|put|patch|delete)' monorepo/tlt/services monorepo/tlt/adapters --include='*.py' -A 5 | grep -c 'response_model='

# Run validation test suite
python -m pytest tests/ -k validation -v --tb=short

# Type check endpoint signatures with mypy
mypy monorepo/tlt/services monorepo/tlt/adapters --strict
```

**Accept when:**
- All FastAPI endpoints in tlt_service and adapters define request/response models as Pydantic BaseModel subclasses
- Grep verification shows response_model parameter usage in at least 80% of router decorators
- Validation test suite passes with 100% success rate for all defined models
- mypy type checking detects no untyped endpoint signatures or return values

<enforcement>
Claude Code MUST NOT skip or defer verification. Pre-commit hooks, CI pipeline, and code review checklist enforce these rules. Violations block builds and merges. Exceptions require documentation with ADR reference and tech lead approval.
</enforcement>