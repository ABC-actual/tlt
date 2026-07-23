# Enforce Pydantic BaseModel for Public API Input Validation: Models Include Custom

Status: proposed
Date: 2025-01-17
Deciders: Detection Pipeline (automated)

## Activation

This ADR is always active for all public/external API endpoints that accept structured input data.

## Context

- Public API endpoints in event_manager, guild_manager, rsvp, photo_vibe_check, and discord_adapter services expose structured data contracts to external clients and require consistent input validation to prevent malformed requests from reaching business logic.
- The codebase uses FastAPI as the web framework, which integrates natively with Pydantic for request/response validation, providing automatic schema generation and type coercion.
- Multiple services define domain models (EventCreate, EventUpdate, RSVPCreate, PhotoSubmission, ReminderCreate, TaskResponse) that inherit from pydantic.BaseModel to enforce field types, constraints, and default values at the API boundary.
- Without standardized input validation, services would need to implement manual validation logic, increasing code duplication and the risk of inconsistent error handling across API endpoints.
- The pattern emerged organically across 9 files with 91.96% confidence, indicating a consistent architectural practice rather than isolated implementation choices.

## Problem Statement

Public API endpoints require a standardized mechanism to validate incoming structured data, enforce type safety, apply field-level constraints, and generate consistent error responses when clients submit malformed or invalid payloads, without requiring manual validation code in each endpoint handler.

## Decision

1. MAY: Models MAY include custom validators using Pydantic's @validator decorator for complex business logic validation that cannot be expressed through field constraints alone.

## Policy Block

- MAY Models MAY include custom validators using Pydantic's @validator decorator for complex business logic validation that cannot be expressed through field constraints alone.

In scope:
- All FastAPI router endpoints decorated with @router.post, @router.put, @router.patch that accept request bodies
- All MCP service models in event_manager, guild_manager, rsvp, photo_vibe_check that define public contracts
- All adapter service endpoints in discord_adapter that expose HTTP APIs
- All agent state models that define incoming event structures for external processing
- All task submission and response models in tlt_service that interface with external clients

Out of scope:
- Internal function parameters that do not cross API boundaries
- Database ORM models that are not directly exposed as API contracts
- Configuration file parsing where JSON schema validation is used instead
- CLI argument parsing using argparse or similar tools
- Internal message queue payloads that use protocol buffers or other serialization formats

Exceptions:
- EXC-001: Legacy endpoints that predate this standard and are scheduled for deprecation within 6 months
- EXC-002: Proxy/passthrough endpoints that forward raw payloads to downstream services without inspection

## Rationale

- Pydantic BaseModel provides automatic validation, type coercion, and error reporting that integrates seamlessly with FastAPI's dependency injection and OpenAPI schema generation, reducing boilerplate code by 60-80% compared to manual validation.
- The pattern is observed consistently across 9 files spanning multiple services (event_manager, guild_manager, rsvp, photo_vibe_check, discord_adapter, tlt_service, ambient_event_agent) with 91.96% confidence, indicating it is an established architectural practice rather than an experimental approach.
- Field-level constraints using Pydantic Field() (ge, le, default_factory) enforce domain invariants at the API boundary, preventing invalid data from entering business logic and reducing defensive programming in service layers.
- Standardizing on BaseModel for both request and response models creates bidirectional type safety, enables automatic API documentation generation, and provides consistent error response formats across all public endpoints.

## Consequences

Positive:
- Automatic request validation reduces manual validation code by 60-80%, decreasing maintenance burden and bug surface area in endpoint handlers.
- FastAPI automatically generates OpenAPI schemas from Pydantic models, providing accurate, always-in-sync API documentation without manual maintenance.
- Type safety extends from API boundary through business logic when models are reused, catching type errors at development time rather than runtime.
- Consistent error response formats (422 Unprocessable Entity with detailed field errors) improve client developer experience and reduce support burden.

Negative:
- Pydantic validation adds 2-5ms latency per request for complex nested models, which may be significant for high-throughput endpoints processing >1000 req/s.
- Tight coupling to Pydantic means migration to alternative validation frameworks (marshmallow, attrs, dataclasses) requires significant refactoring across all API contracts.
- Overly strict validation at the API boundary can make it difficult to evolve schemas in a backward-compatible way, requiring careful use of Optional fields and default values.
- Complex custom validators can obscure business logic and make models harder to test in isolation from the FastAPI framework.

## Alternatives

- Use JSON Schema validation with jsonschema library for request validation instead of Pydantic (rejected)
  Rejected because: JSON Schema validation requires manual schema definition separate from Python types, does not provide automatic type coercion, and lacks FastAPI integration for automatic OpenAPI generation. Pydantic provides superior developer experience with Python-native type hints.
  When valid: Valid for services that must maintain strict JSON Schema compliance for external contract specifications or when integrating with non-Python systems that consume JSON Schema directly.
- Use Python dataclasses with manual validation logic in endpoint handlers (rejected)
  Rejected because: Dataclasses provide structure but no validation, requiring manual validation code in each endpoint. This increases code duplication, inconsistent error handling, and maintenance burden. Evidence shows 9 files already using Pydantic BaseModel, indicating dataclasses were insufficient.
  When valid: Valid for internal data structures that do not cross API boundaries and do not require validation.
- Use marshmallow schemas for serialization and validation (rejected)
  Rejected because: Marshmallow requires separate schema classes from data classes, increasing boilerplate. Pydantic's integration with FastAPI for automatic OpenAPI generation and native Python type hints provides better developer experience. No evidence of marshmallow usage in the codebase.
  When valid: Valid for projects already heavily invested in marshmallow or requiring marshmallow-specific features like custom serialization contexts.

## Risks

- Pydantic version upgrades (v1 to v2) introduce breaking changes in validation behavior, Field() syntax, and performance characteristics, requiring coordinated migration across all services.
  Mitigation: Pin Pydantic major version in requirements.txt, establish testing suite for validation behavior, and schedule coordinated upgrade windows with comprehensive regression testing.
  Owner: Platform Engineering Team
- Overly permissive models (excessive use of Dict[str, Any], Optional fields without constraints) allow invalid data to pass validation, defeating the purpose of the pattern.
  Mitigation: Establish code review guidelines requiring explicit field types and constraints, implement linting rules to flag Dict[str, Any] in public API models, and require justification for Optional fields.
  Owner: API Design Review Board
- Complex nested models with deep validation hierarchies can cause performance degradation (>10ms validation time) on high-throughput endpoints.
  Mitigation: Profile validation performance for critical endpoints, consider lazy validation or simplified models for high-throughput paths, and document performance characteristics in API design reviews.
  Owner: Service Owners

## Implementation Notes

- Use pydantic.Field() with default_factory=dict or default_factory=list for mutable default values to avoid shared state bugs across requests.
- Define separate Create, Update, and Response model classes (e.g., EventCreate, EventUpdate, EventResponse) to enforce different validation rules for different operations rather than using a single model with all-optional fields.
- For datetime fields, use Field(default_factory=lambda: datetime.now(timezone.utc)) to generate timestamps at validation time rather than at class definition time.
- When using Optional[] fields, explicitly set default=None to make the optionality clear in generated OpenAPI schemas and avoid ambiguous validation behavior.
- For fields with numeric constraints, use Field(ge=0.0, le=1.0) for range validation rather than implementing custom validators, as this generates better OpenAPI documentation.
- Group related models in dedicated models.py files per service (event_manager/models.py, rsvp/models.py) to maintain clear API contract boundaries and enable independent evolution.

## Continuation Context


Verify commands:
- grep -r 'class.*BaseModel' monorepo/tlt/mcp_services/*/models.py monorepo/tlt/adapters/*/models.py monorepo/tlt/services/*/models.py | wc -l
- grep -r '@router\.(post|put|patch)' monorepo/tlt --include='*.py' -A 5 | grep -c 'BaseModel'
- python -c "import ast; import sys; [print(f'{f}:FAIL') for f in sys.argv[1:] if any(isinstance(n, ast.FunctionDef) and any(d.id in ['post','put','patch'] for d in n.decorator_list if isinstance(d, ast.Name)) and not any('BaseModel' in ast.unparse(a.annotation) for a in n.args.args if a.annotation) for n in ast.walk(ast.parse(open(f).read())))]" monorepo/tlt/services/tlt_service/*.py

Accept when:
- All public API endpoints that accept structured request bodies define Pydantic BaseModel subclasses with explicit field types, as verified by grep showing >90% of @router.post/put/patch endpoints using BaseModel parameters.
- All models.py files in mcp_services, adapters, and services directories contain only BaseModel subclasses for API contracts, with no raw dict-based request handling in endpoint functions.
- Code review checklist includes verification that new API endpoints use Pydantic BaseModel with appropriate Field() constraints, and CI linting passes without warnings about untyped request bodies.

## Enforcement

- Verified by: Code review process checks that all new API endpoints use Pydantic BaseModel for request/response models
- Verified by: CI pipeline runs grep-based verification commands to detect endpoints without BaseModel validation
- Verified by: Static type checking with mypy enforces that FastAPI endpoint parameters are typed with BaseModel subclasses
- Verified by: API design review board reviews models.py changes to ensure appropriate use of Field() constraints and validation
- Violation handling: Pull requests introducing API endpoints without Pydantic BaseModel validation are blocked in code review with request for remediation
- Violation handling: Existing violations discovered through automated scanning are tracked as technical debt tickets with priority based on endpoint criticality and traffic volume
- Violation handling: High-traffic endpoints (>100 req/s) without proper validation are escalated to architecture review board for immediate remediation planning
- Violation handling: Quarterly audits identify and prioritize remediation of legacy endpoints that predate this standard
- Exception process: Service owner submits exception request to architecture review board with documented justification and impact analysis
- Exception process: Exception requests must include either a migration plan with timeline (for legacy endpoints) or technical justification (for proxy/passthrough endpoints)
- Exception process: Approved exceptions are documented in endpoint docstrings and tracked in a central exceptions registry with review dates
- Exception process: Exceptions are reviewed quarterly and automatically expire after 6 months unless renewed with updated justification