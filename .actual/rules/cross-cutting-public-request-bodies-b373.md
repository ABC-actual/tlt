# Adopt Pydantic BaseModel for Public API Contract Validation: Public Request Bodies

These rules are ALWAYS ACTIVE for all public/external API endpoints and data transfer objects in the monorepo/tlt namespace, including FastAPI router endpoints, MCP service models, agent state models, adapter models, and service monitoring response models.

### Rules

- **R-PYDANTIC-001** MUST: All public API request bodies MUST be defined as Pydantic BaseModel subclasses with explicit field types and validation constraints.
- **R-PYDANTIC-002** MUST: All FastAPI router endpoints with request bodies use Pydantic BaseModel subclasses for type hints.
- **R-PYDANTIC-003** MUST: All response_model parameters in router decorators reference Pydantic BaseModel subclasses.
- **R-PYDANTIC-004** MUST: No mutable default values (dict, list) appear without Field(default_factory=...) in model definitions.
- **R-PYDANTIC-005** SHOULD: Place model definitions in dedicated models.py modules adjacent to router definitions for clear contract visibility.
- **R-PYDANTIC-006** SHOULD: Use separate Create/Update/Response model variants (e.g., EventCreate, EventUpdate, EventResponse) to enforce appropriate field requirements per operation type.
- **R-PYDANTIC-007** SHOULD: Leverage Field(default_factory=dict) for metadata fields to enable extensibility without schema changes.
- **R-PYDANTIC-008** SHOULD: Include docstrings on model classes and fields to populate OpenAPI schema descriptions for API consumers.

### Verify

```bash
# Count BaseModel subclasses in models.py files
grep -r 'class.*BaseModel' monorepo/tlt --include='*.py' | grep -E '(models\.py|router|endpoint)' | wc -l

# Count FastAPI endpoints with BaseModel type hints
grep -r '@router\.(post|put|patch)' monorepo/tlt --include='*.py' -A 5 | grep -E '(: BaseModel|-> BaseModel)' | wc -l

# Verify BaseModel usage in MCP service models
python -c "import ast; import sys; tree = ast.parse(open(sys.argv[1]).read()); print(any(isinstance(n, ast.ClassDef) and any(b.id == 'BaseModel' for b in n.bases if isinstance(b, ast.Name)) for n in ast.walk(tree)))" monorepo/tlt/mcp_services/*/models.py
```

**Accept when:**
- All FastAPI router endpoints with request bodies use Pydantic BaseModel subclasses for type hints
- All response_model parameters in router decorators reference Pydantic BaseModel subclasses
- No mutable default values (dict, list) appear without Field(default_factory=...) in model definitions
- Models are placed in dedicated models.py modules adjacent to router definitions
- Complex models use separate Create/Update/Response variants for operation-specific field requirements

<enforcement>
Claude Code MUST NOT skip or defer verification. Pre-commit hooks running mypy type checking and CI pipeline validation that all FastAPI endpoints have typed request/response models are mandatory. Code review must block merges if validation constraints are missing for user input fields.
</enforcement>