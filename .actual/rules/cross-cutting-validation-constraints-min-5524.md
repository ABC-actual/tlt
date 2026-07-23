# Adopt Pydantic BaseModel for Public API Contract Validation: Validation Constraints Min

These rules are ALWAYS ACTIVE for all public/external API endpoints and data transfer objects in the monorepo/tlt namespace, including FastAPI router endpoints, MCP service models, agent state models, adapter models, and service monitoring response models.

### Rules

- **R-PYDANTIC-001** SHOULD: Validation constraints (ge, le, min_length, max_length) SHOULD be declared using Field() parameters for numeric and string bounds.

### Verify

```bash
# Count BaseModel classes in API-adjacent modules
grep -r 'class.*BaseModel' monorepo/tlt --include='*.py' | grep -E '(models\.py|router|endpoint)' | wc -l

# Count router endpoints with BaseModel type hints
grep -r '@router\.(post|put|patch)' monorepo/tlt --include='*.py' -A 5 | grep -E '(: BaseModel|-> BaseModel)' | wc -l

# Verify BaseModel inheritance in MCP service models
python -c "import ast; import sys; tree = ast.parse(open(sys.argv[1]).read()); print(any(isinstance(n, ast.ClassDef) and any(b.id == 'BaseModel' for b in n.bases if isinstance(b, ast.Name)) for n in ast.walk(tree)))" monorepo/tlt/mcp_services/*/models.py
```

**Accept when:**
- All FastAPI router endpoints with request bodies use Pydantic BaseModel subclasses for type hints
- All response_model parameters in router decorators reference Pydantic BaseModel subclasses
- No mutable default values (dict, list) appear without Field(default_factory=...) in model definitions
- Validation constraints on numeric fields use ge/le parameters
- Validation constraints on string fields use min_length/max_length parameters

<enforcement>
Claude Code MUST NOT skip or defer verification. Pre-commit hooks and CI pipeline validation are mandatory. Code review must enforce Pydantic model type hints for all new API endpoints. Violations block merge and cause CI build failure.
</enforcement>