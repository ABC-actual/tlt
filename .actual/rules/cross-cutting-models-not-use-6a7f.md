# Adopt Pydantic BaseModel for Public API Contract Validation: Models Not Use

These rules are ALWAYS ACTIVE for all public/external API endpoints and data transfer objects in the monorepo/tlt namespace, including FastAPI router endpoints, MCP service models, agent state models, adapter models, and service monitoring response models.

### Rules

- **R-PYDANTIC-001** MUST NOT: Models MUST NOT use bare dict or list as default values without Field(default_factory=...)

### Verify

```bash
# Count BaseModel usage across API modules
grep -r 'class.*BaseModel' monorepo/tlt --include='*.py' | grep -E '(models\.py|router|endpoint)' | wc -l

# Verify router endpoints use BaseModel type hints
grep -r '@router\.(post|put|patch)' monorepo/tlt --include='*.py' -A 5 | grep -E '(: BaseModel|-> BaseModel)' | wc -l

# Check for mutable defaults in BaseModel subclasses
grep -r 'class.*BaseModel' monorepo/tlt --include='*.py' -A 20 | grep -E '(= \{|= \[)' | grep -v 'Field(default_factory' | wc -l
```

**Accept when:**
- All FastAPI router endpoints with request bodies use Pydantic BaseModel subclasses for type hints
- All response_model parameters in router decorators reference Pydantic BaseModel subclasses
- No mutable default values (dict, list) appear without Field(default_factory=...) in model definitions
- Grep for bare dict/list defaults returns zero matches in model definitions

<enforcement>
Claude Code MUST NOT skip or defer verification of mutable default values in Pydantic models. All new API models MUST be checked against R-PYDANTIC-001 before approval.
</enforcement>