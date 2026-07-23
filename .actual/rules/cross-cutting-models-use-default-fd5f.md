# Enforce Pydantic BaseModel for Public API Input Validation: Models Use Default

These rules are ALWAYS ACTIVE for all FastAPI router endpoints decorated with @router.post, @router.put, @router.patch that accept request bodies, all MCP service models in event_manager, guild_manager, rsvp, photo_vibe_check that define public contracts, all adapter service endpoints in discord_adapter that expose HTTP APIs, all agent state models that define incoming event structures for external processing, and all task submission and response models in tlt_service that interface with external clients.

### Rules

- **R-PYDANTIC-001** MUST: All public API endpoints that accept structured request bodies define Pydantic BaseModel subclasses with explicit field types.
- **R-PYDANTIC-002** SHOULD: Models SHOULD use default_factory for mutable default values (lists, dicts) to avoid shared state bugs.
- **R-PYDANTIC-003** SHOULD: Define separate Create, Update, and Response model classes (e.g., EventCreate, EventUpdate, EventResponse) to enforce different validation rules for different operations rather than using a single model with all-optional fields.
- **R-PYDANTIC-004** SHOULD: For datetime fields, use Field(default_factory=lambda: datetime.now(timezone.utc)) to generate timestamps at validation time rather than at class definition time.
- **R-PYDANTIC-005** SHOULD: When using Optional[] fields, explicitly set default=None to make the optionality clear in generated OpenAPI schemas and avoid ambiguous validation behavior.
- **R-PYDANTIC-006** SHOULD: For fields with numeric constraints, use Field(ge=0.0, le=1.0) for range validation rather than implementing custom validators, as this generates better OpenAPI documentation.
- **R-PYDANTIC-007** SHOULD: Group related models in dedicated models.py files per service (event_manager/models.py, rsvp/models.py) to maintain clear API contract boundaries and enable independent evolution.

### Verify

```bash
# Count BaseModel definitions across service models
grep -r 'class.*BaseModel' monorepo/tlt/mcp_services/*/models.py monorepo/tlt/adapters/*/models.py monorepo/tlt/services/*/models.py | wc -l

# Verify router endpoints use BaseModel parameters
grep -r '@router\.(post|put|patch)' monorepo/tlt --include='*.py' -A 5 | grep -c 'BaseModel'

# Detect endpoints without BaseModel validation
python -c "import ast; import sys; [print(f'{f}:FAIL') for f in sys.argv[1:] if any(isinstance(n, ast.FunctionDef) and any(d.id in ['post','put','patch'] for d in n.decorator_list if isinstance(d, ast.Name)) and not any('BaseModel' in ast.unparse(a.annotation) for a in n.args.args if a.annotation) for n in ast.walk(ast.parse(open(f).read())))]" monorepo/tlt/services/tlt_service/*.py
```

**Accept when:**
- All public API endpoints that accept structured request bodies define Pydantic BaseModel subclasses with explicit field types, as verified by grep showing >90% of @router.post/put/patch endpoints using BaseModel parameters.
- All models.py files in mcp_services, adapters, and services directories contain only BaseModel subclasses for API contracts, with no raw dict-based request handling in endpoint functions.
- Code review checklist includes verification that new API endpoints use Pydantic BaseModel with appropriate Field() constraints, and CI linting passes without warnings about untyped request bodies.
- All mutable default values in models use default_factory to prevent shared state bugs across requests.

<enforcement>
Claude Code MUST NOT skip or defer verification. All new API endpoints MUST use Pydantic BaseModel for request/response models. Pull requests introducing API endpoints without BaseModel validation are blocked in code review with request for remediation.
</enforcement>