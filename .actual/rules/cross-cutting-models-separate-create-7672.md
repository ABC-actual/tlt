# Adopt Pydantic BaseModel for Public API Contract Validation: Models Separate Create

These rules are ALWAYS ACTIVE for all public/external API endpoints and data transfer objects in the monorepo/tlt namespace, including FastAPI router endpoints, MCP service models, agent state models, adapter models, and service monitoring response models.

### Rules

- **R-PYDANTIC-001** SHOULD: Models SHOULD separate Create, Update, and Response variants to enforce appropriate field requirements per operation.
- **R-PYDANTIC-002** MUST: All FastAPI router endpoints accepting request bodies MUST use Pydantic BaseModel subclasses for type hints.
- **R-PYDANTIC-003** MUST: All response_model parameters in router decorators MUST reference Pydantic BaseModel subclasses.
- **R-PYDANTIC-004** MUST: Mutable default values (dict, list) MUST NOT appear without Field(default_factory=...) in model definitions.
- **R-PYDANTIC-005** SHOULD: Model definitions SHOULD be placed in dedicated models.py modules adjacent to router definitions for clear contract visibility.
- **R-PYDANTIC-006** SHOULD: Model classes and fields SHOULD include docstrings to populate OpenAPI schema descriptions for API consumers.

### Verify

```bash
# Count BaseModel classes in models.py files
grep -r 'class.*BaseModel' monorepo/tlt --include='*.py' | grep -E '(models\.py|router|endpoint)' | wc -l

# Count router endpoints with BaseModel type hints
grep -r '@router\.(post|put|patch)' monorepo/tlt --include='*.py' -A 5 | grep -E '(: BaseModel|-> BaseModel)' | wc -l

# Verify BaseModel inheritance in MCP service models
python -c "import ast; import sys; tree = ast.parse(open(sys.argv[1]).read()); print(any(isinstance(n, ast.ClassDef) and any(b.id == 'BaseModel' for b in n.bases if isinstance(b, ast.Name)) for n in ast.walk(tree)))" monorepo/tlt/mcp_services/*/models.py

# Check for mutable defaults without Field(default_factory=...)
grep -r 'def __init__' monorepo/tlt --include='*.py' -A 10 | grep -E '(= \{|= \[)' | grep -v 'default_factory'
```

**Accept when:**
- All FastAPI router endpoints with request bodies use Pydantic BaseModel subclasses for type hints
- All response_model parameters in router decorators reference Pydantic BaseModel subclasses
- No mutable default values (dict, list) appear without Field(default_factory=...) in model definitions
- Create, Update, and Response model variants are used to enforce appropriate field requirements per operation type
- Model definitions are located in dedicated models.py modules adjacent to router definitions

<enforcement>
Claude Code MUST NOT skip or defer verification. Pre-commit hooks running mypy type checking on modified API modules, CI pipeline validation that all FastAPI endpoints have typed request/response models, and code review checklists are mandatory. CI build fails if new endpoints lack Pydantic model type hints. Code review blocks merge if validation constraints are missing for user input fields.
</enforcement>