# Adopt Pydantic BaseModel for Public API Contract Validation: Timestamp Fields Use

These rules are ALWAYS ACTIVE for all public/external API endpoints and data transfer objects in the monorepo/tlt namespace, including FastAPI router endpoints, MCP service models, agent state models, adapter models, and service monitoring response models.

### Rules

- **R-PYDANTIC-001** MUST: Timestamp fields MUST use `datetime` type with timezone-aware defaults (`datetime.now(timezone.utc)`).

### Verify

```bash
# Count BaseModel subclasses in API-adjacent modules
grep -r 'class.*BaseModel' monorepo/tlt --include='*.py' | grep -E '(models\.py|router|endpoint)' | wc -l

# Count FastAPI endpoints with BaseModel type hints
grep -r '@router\.(post|put|patch)' monorepo/tlt --include='*.py' -A 5 | grep -E '(: BaseModel|-> BaseModel)' | wc -l

# Verify BaseModel usage in MCP service models
python -c "import ast; import sys; tree = ast.parse(open(sys.argv[1]).read()); print(any(isinstance(n, ast.ClassDef) and any(b.id == 'BaseModel' for b in n.bases if isinstance(b, ast.Name)) for n in ast.walk(tree)))" monorepo/tlt/mcp_services/*/models.py

# Check for timezone-aware datetime defaults in timestamp fields
grep -r 'datetime\.now(timezone\.utc)' monorepo/tlt --include='*.py' | grep -E '(default|default_factory)' | wc -l
```

**Accept when:**
- All FastAPI router endpoints with request bodies use Pydantic BaseModel subclasses for type hints
- All `response_model` parameters in router decorators reference Pydantic BaseModel subclasses
- No mutable default values (dict, list) appear without `Field(default_factory=...)` in model definitions
- Timestamp fields in public API models use `datetime` type with `timezone.utc` awareness
- No untyped `Dict[str, Any]` request bodies in new endpoints (except documented exceptions EXC-001, EXC-002)

<enforcement>
Claude Code MUST NOT skip or defer verification. All new public API endpoints MUST use Pydantic BaseModel with timezone-aware datetime fields. CI build fails if endpoints lack typed models or timestamp fields lack UTC timezone awareness.
</enforcement>