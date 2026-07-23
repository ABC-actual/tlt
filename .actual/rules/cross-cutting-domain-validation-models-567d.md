# Standardize Pydantic BaseModel for Domain Validation in FastAPI Endpoints: Domain Validation Models

These rules are ALWAYS ACTIVE for all FastAPI endpoint implementations requiring request/response validation across tlt_service and adapter modules.

### Rules

- **R-PYDANTIC-001** MUST: Domain validation models MUST declare explicit field types using Python type annotations (str, int, datetime, Optional, List, Dict).

### Verify

```bash
# Count BaseModel subclasses in service and adapter modules
grep -r 'class.*BaseModel' monorepo/tlt/services monorepo/tlt/adapters --include='*.py' | wc -l

# Verify response_model parameter usage in router decorators
grep -r '@router\.(post|get|put|patch|delete)' monorepo/tlt/services monorepo/tlt/adapters --include='*.py' -A 5 | grep -c 'response_model='

# Run validation test suite
python -m pytest tests/ -k validation -v --tb=short
```

**Accept when:**
- All FastAPI endpoints in tlt_service and adapters define request/response models as Pydantic BaseModel subclasses
- Grep verification shows response_model parameter usage in at least 80% of router decorators
- Validation test suite passes with 100% success rate for all defined models

<enforcement>
Claude Code MUST NOT skip or defer verification. Pre-commit hooks run mypy type checking to detect untyped endpoint signatures. CI pipeline executes pytest validation tests for all BaseModel classes. Code review checklist requires verification of response_model declarations in router decorators. Violations trigger CI build failures and code review blocks.
</enforcement>