# Enforce Pydantic BaseModel for Public API Input Validation: Endpoint Handlers Not

These rules are ALWAYS ACTIVE for all public/external API endpoints in event_manager, guild_manager, rsvp, photo_vibe_check, discord_adapter, tlt_service, and ambient_event_agent services that accept structured input data.

### Rules

- **R-API-001** MUST_NOT: API endpoint handlers MUST NOT accept raw dictionaries or untyped request bodies for structured data without Pydantic BaseModel validation.
- **R-API-002** MUST: All FastAPI router endpoints decorated with @router.post, @router.put, @router.patch that accept request bodies MUST define Pydantic BaseModel subclasses with explicit field types.
- **R-API-003** MUST: All MCP service models in event_manager, guild_manager, rsvp, photo_vibe_check that define public contracts MUST inherit from pydantic.BaseModel.
- **R-API-004** MUST: All adapter service endpoints in discord_adapter that expose HTTP APIs MUST use Pydantic BaseModel for request/response validation.
- **R-API-005** MUST: All agent state models that define incoming event structures for external processing MUST use Pydantic BaseModel.
- **R-API-006** MUST: All task submission and response models in tlt_service that interface with external clients MUST use Pydantic BaseModel.
- **R-API-007** SHOULD: Define separate Create, Update, and Response model classes (e.g., EventCreate, EventUpdate, EventResponse) to enforce different validation rules for different operations.
- **R-API-008** SHOULD: Use pydantic.Field() with default_factory=dict or default_factory=list for mutable default values to avoid shared state bugs across requests.
- **R-API-009** SHOULD: For datetime fields, use Field(default_factory=lambda: datetime.now(timezone.utc)) to generate timestamps at validation time.
- **R-API-010** SHOULD: When using Optional[] fields, explicitly set default=None to make optionality clear in generated OpenAPI schemas.
- **R-API-011** SHOULD: For fields with numeric constraints, use Field(ge=0.0, le=1.0) for range validation rather than implementing custom validators.
- **R-API-012** SHOULD: Group related models in dedicated models.py files per service (event_manager/models.py, rsvp/models.py) to maintain clear API contract boundaries.

### Verify

```bash
# Count BaseModel definitions across services
grep -r 'class.*BaseModel' monorepo/tlt/mcp_services/*/models.py monorepo/tlt/adapters/*/models.py monorepo/tlt/services/*/models.py | wc -l

# Verify @router endpoints use BaseModel parameters
grep -r '@router\.(post|put|patch)' monorepo/tlt --include='*.py' -A 5 | grep -c 'BaseModel'

# Detect endpoints without BaseModel validation
python -c "import ast; import sys; [print(f'{f}:FAIL') for f in sys.argv[1:] if any(isinstance(n, ast.FunctionDef) and any(d.id in ['post','put','patch'] for d in n.decorator_list if isinstance(d, ast.Name)) and not any('BaseModel' in ast.unparse(a.annotation) for a in n.args.args if a.annotation) for n in ast.walk(ast.parse(open(f).read())))]" monorepo/tlt/services/tlt_service/*.py
```

**Accept when:**
- All public API endpoints that accept structured request bodies define Pydantic BaseModel subclasses with explicit field types, as verified by grep showing >90% of @router.post/put/patch endpoints using BaseModel parameters.
- All models.py files in mcp_services, adapters, and services directories contain only BaseModel subclasses for API contracts, with no raw dict-based request handling in endpoint functions.
- Code review checklist includes verification that new API endpoints use Pydantic BaseModel with appropriate Field() constraints, and CI linting passes without warnings about untyped request bodies.
- Static type checking with mypy enforces that FastAPI endpoint parameters are typed with BaseModel subclasses.

<enforcement>
Claude Code MUST NOT skip or defer verification. All new API endpoints MUST use Pydantic BaseModel for request/response models. Pull requests introducing API endpoints without BaseModel validation MUST be blocked in code review. Existing violations discovered through automated scanning MUST be tracked as technical debt tickets. High-traffic endpoints (>100 req/s) without proper validation MUST be escalated to architecture review board for immediate remediation planning.
</enforcement>