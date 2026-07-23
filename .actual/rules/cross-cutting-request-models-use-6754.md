# Adopt Pydantic BaseModel for Public API Contract Validation: Request Models Use

These rules are ALWAYS ACTIVE for all public/external API endpoints and data transfer objects in the monorepo/tlt namespace, including FastAPI router endpoints, MCP service models, agent state models, adapter models, and service monitoring response models.

### Rules

- **R-PYDANTIC-001** MUST: Request models MUST use Field() with default_factory for mutable defaults (dict, list) to prevent shared state bugs.

### Verify

```bash
# Count BaseModel subclasses in models.py and router-adjacent files
grep -r 'class.*BaseModel' monorepo/tlt --include='*.py' | grep -E '(models\.py|router|endpoint)' | wc -l

# Count FastAPI endpoints with BaseModel type hints
grep -r '@router\.(post|put|patch)' monorepo/tlt --include='*.py' -A 5 | grep -E '(: BaseModel|-> BaseModel)' | wc -l

# Verify BaseModel usage in MCP service models
python -c "import ast; import sys; tree = ast.parse(open(sys.argv[1]).read()); print(any(isinstance(n, ast.ClassDef) and any(b.id == 'BaseModel' for b in n.bases if isinstance(b, ast.Name)) for n in ast.walk(tree)))" monorepo/tlt/mcp_services/*/models.py

# Check for mutable defaults without Field(default_factory=...)
grep -r 'Field()' monorepo/tlt --include='*.py' | grep -v 'default_factory' | wc -l
```

**Accept when:**
- All FastAPI router endpoints with request bodies use Pydantic BaseModel subclasses for type hints
- All response_model parameters in router decorators reference Pydantic BaseModel subclasses
- No mutable default values (dict, list) appear without Field(default_factory=...) in model definitions
- Request models in event_manager/models.py, ambient_event_agent/state/state.py, photo_vibe_check/models.py, rsvp/models.py, discord_adapter/reminder.py, and monitor.py follow the pattern

<enforcement>
Claude Code MUST NOT skip or defer verification. Pre-commit hooks running mypy type checking on modified API modules, CI pipeline validation that all FastAPI endpoints have typed request/response models, and code review checklists are mandatory enforcement gates.
</enforcement>