# Standardize Pydantic BaseModel for Domain Validation in FastAPI Endpoints: Validation Models Colocated

These rules are ALWAYS ACTIVE for all FastAPI endpoint implementations requiring request/response validation across tlt_service and adapter modules.

### Rules

- **R-VALIDATION-001** SHOULD: Validation models SHOULD be colocated with their corresponding router definitions or in dedicated schema modules.
- **R-VALIDATION-002** MUST: All FastAPI router endpoints in tlt_service and adapter modules MUST use Pydantic BaseModel subclasses for request body validation on POST, PUT, PATCH operations.
- **R-VALIDATION-003** MUST: All HTTP endpoints MUST declare response_model parameter in router decorators to enforce API contracts and enable automatic OpenAPI schema generation.
- **R-VALIDATION-004** SHOULD: Response serialization for all HTTP methods SHOULD use Pydantic BaseModel subclasses to ensure type safety across HTTP boundaries.
- **R-VALIDATION-005** SHOULD: Health check endpoints returning structured status objects SHOULD use Pydantic BaseModel for response serialization.
- **R-VALIDATION-006** SHOULD: Batch operation endpoints with list-based request/response models SHOULD use List[ModelClass] type hints to ensure proper validation of collection items.
- **R-VALIDATION-007** SHOULD: Validation models SHOULD include docstrings to populate OpenAPI schema descriptions automatically.
- **R-VALIDATION-008** SHOULD: Complex validation logic SHOULD be kept focused on structure and types; business logic validation SHOULD be implemented in separate service layer functions.
- **R-VALIDATION-009** MAY: Endpoints returning raw file streams, binary data, or streaming responses MAY be exempted from BaseModel serialization (EXC-001).
- **R-VALIDATION-010** MAY: Third-party webhook receivers that must accept arbitrary JSON payloads MAY be exempted from upfront BaseModel validation (EXC-002).

### Verify

```bash
# Count BaseModel classes defined in service and adapter modules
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
Claude Code MUST NOT skip or defer verification. Pre-commit hooks MUST run mypy type checking. CI pipeline MUST execute pytest validation tests. Code review MUST verify response_model declarations. CI build MUST fail if mypy detects untyped endpoint parameters. Code review MUST block merge if endpoints lack BaseModel validation.
</enforcement>