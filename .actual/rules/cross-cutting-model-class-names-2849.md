# Standardize Pydantic BaseModel for Domain Validation in FastAPI Endpoints: Model Class Names

These rules are ALWAYS ACTIVE for all FastAPI endpoint implementations in tlt_service and adapter modules requiring request/response validation.

### Rules

- **R-PYDANTIC-001** SHOULD: Model class names SHOULD follow the pattern {Domain}{Purpose} (e.g., TaskResponse, ReminderCreate, ServiceStatusResponse).

### Verify

```bash
# Count BaseModel subclasses across service and adapter modules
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
- Model class names follow the {Domain}{Purpose} pattern consistently across the codebase

<enforcement>
Claude Code MUST NOT skip or defer verification. Pre-commit hooks run mypy type checking to detect untyped endpoint signatures. CI pipeline executes pytest validation tests for all BaseModel classes. Code review checklist requires verification of response_model declarations in router decorators. Violations trigger CI build failures and code review blocks.
</enforcement>