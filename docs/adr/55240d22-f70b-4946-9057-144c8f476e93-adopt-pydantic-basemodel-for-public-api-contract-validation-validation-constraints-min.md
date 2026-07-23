# Adopt Pydantic BaseModel for Public API Contract Validation: Validation Constraints Min

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Activation

This ADR is ALWAYS ACTIVE for all public/external API endpoints and data transfer objects in the monorepo/tlt namespace.

## Context

- The codebase exposes multiple public API surfaces including event management, RSVP tracking, photo submission, reminder scheduling, and service monitoring endpoints that require consistent input validation and output serialization
- Seven distinct modules (event_manager/models.py, ambient_event_agent/state/state.py, event_manager_clean.py, photo_vibe_check/models.py, rsvp/models.py, discord_adapter/reminder.py, monitor.py) demonstrate consistent use of Pydantic BaseModel for domain validation across API boundaries
- FastAPI framework integration requires typed request/response models for automatic OpenAPI schema generation, request validation, and response serialization
- External clients including Discord adapters, CloudEvent processors, and monitoring systems interact with these APIs and require predictable contract enforcement
- The pattern emerged organically across MCP services (event_manager, photo_vibe_check, rsvp), adapters (discord_adapter), and core services (tlt_service) indicating a de facto standard

## Problem Statement

Public API endpoints require runtime validation of incoming data, type-safe serialization of outgoing responses, and machine-readable contract documentation to prevent malformed requests, ensure data integrity across service boundaries, and enable automatic client code generation. Without standardized validation models, each endpoint would implement ad-hoc validation logic leading to inconsistent error handling, security vulnerabilities from unvalidated input, and maintenance burden from duplicated validation code.

## Decision

1. SHOULD: Validation constraints (ge, le, min_length, max_length) SHOULD be declared using Field() parameters for numeric and string bounds

## Policy Block

- SHOULD Validation constraints (ge, le, min_length, max_length) SHOULD be declared using Field() parameters for numeric and string bounds

In scope:
- All FastAPI router endpoints accepting request bodies
- All FastAPI router endpoints returning structured responses
- MCP service models (event_manager, rsvp, photo_vibe_check)
- Agent state models (ambient_event_agent/state)
- Adapter models (discord_adapter/reminder)
- Service monitoring and health check response models

Out of scope:
- Internal function parameters within a single module
- Database ORM models (SQLAlchemy, etc.)
- CLI argument parsing
- Configuration file schemas
- Test fixtures and mock data

Exceptions:
- EXC-001: Legacy endpoints undergoing migration may temporarily accept untyped Dict[str, Any] request bodies
- EXC-002: Proxy/passthrough endpoints forwarding opaque payloads to external systems

## Rationale

- Evidence shows 7 files across 3 service categories (MCP services, agents, adapters) consistently using Pydantic BaseModel for API contracts, indicating proven viability at scale
- FastAPI framework provides automatic OpenAPI schema generation, request validation, and response serialization when using Pydantic models, eliminating manual validation code
- Type-safe models enable static analysis tools (mypy, pyright) to catch contract violations at development time rather than runtime
- Pydantic's Field() constraints (ge, le, default_factory) provide declarative validation that is self-documenting and reduces boilerplate compared to imperative validation logic

## Consequences

Positive:
- Automatic request validation with detailed error messages for malformed input reduces debugging time and improves API usability
- OpenAPI schema generation enables automatic client SDK generation and interactive API documentation
- Type safety catches contract violations during development and code review rather than production
- Consistent validation patterns across services reduce cognitive load and onboarding time for new developers

Negative:
- Pydantic dependency adds runtime overhead for validation (typically 10-50μs per model instantiation)
- Complex validation logic may require custom validators increasing model complexity
- Breaking schema changes require coordinated client updates and versioning strategy
- Nested model hierarchies can create verbose type definitions and import dependencies

## Alternatives

- Use dataclasses with manual validation logic (rejected)
  Rejected because: Requires duplicated validation code per endpoint, no automatic OpenAPI schema generation, and lacks runtime type coercion
  When valid: Internal data structures not exposed via API boundaries
- Use marshmallow schemas for validation and serialization (rejected)
  Rejected because: Separate schema and model classes increase boilerplate, less tight FastAPI integration, and weaker type inference for static analysis
  When valid: Projects already standardized on marshmallow with significant existing schemas
- Accept untyped Dict[str, Any] and validate manually (rejected)
  Rejected because: No compile-time type checking, manual validation is error-prone and inconsistent, no automatic documentation generation
  When valid: Rapid prototyping or proxy endpoints with opaque payloads

## Risks

- Pydantic v2 migration may break existing models due to API changes in Field() and validators
  Mitigation: Pin pydantic version in requirements.txt, create migration guide, and test thoroughly before upgrading
  Owner: Platform Engineering Team
- Complex nested models may cause performance degradation on high-throughput endpoints
  Mitigation: Profile validation overhead, use model_validate() for batch operations, consider caching validated instances
  Owner: Service Owners
- Overly strict validation may reject valid edge cases causing production incidents
  Mitigation: Use SHOULD-level constraints for business logic validation, reserve MUST for security/safety, implement gradual rollout with monitoring
  Owner: API Owners

## Implementation Notes

- Place model definitions in dedicated models.py modules adjacent to router definitions for clear contract visibility
- Use separate Create/Update/Response model variants (e.g., EventCreate, EventUpdate, EventResponse) to enforce appropriate field requirements per operation type
- Leverage Field(default_factory=dict) for metadata fields to enable extensibility without schema changes
- Include docstrings on model classes and fields to populate OpenAPI schema descriptions for API consumers

## Continuation Context


Verify commands:
- grep -r 'class.*BaseModel' monorepo/tlt --include='*.py' | grep -E '(models\.py|router|endpoint)' | wc -l
- grep -r '@router\.(post|put|patch)' monorepo/tlt --include='*.py' -A 5 | grep -E '(: BaseModel|-> BaseModel)' | wc -l
- python -c "import ast; import sys; tree = ast.parse(open(sys.argv[1]).read()); print(any(isinstance(n, ast.ClassDef) and any(b.id == 'BaseModel' for b in n.bases if isinstance(b, ast.Name)) for n in ast.walk(tree)))" monorepo/tlt/mcp_services/*/models.py

Accept when:
- All FastAPI router endpoints with request bodies use Pydantic BaseModel subclasses for type hints
- All response_model parameters in router decorators reference Pydantic BaseModel subclasses
- No mutable default values (dict, list) appear without Field(default_factory=...) in model definitions

## Enforcement

- Verified by: Pre-commit hooks running mypy type checking on modified API modules
- Verified by: CI pipeline validation that all FastAPI endpoints have typed request/response models
- Verified by: Code review checklist requiring Pydantic models for new API endpoints
- Violation handling: CI build fails if new endpoints lack Pydantic model type hints
- Violation handling: Code review blocks merge if validation constraints are missing for user input fields
- Violation handling: Runtime warnings logged for endpoints returning untyped responses (monitoring for legacy code)
- Exception process: Submit exception request via architecture review board with justification and migration plan
- Exception process: Document exception in endpoint docstring with EXC-XXX reference and expiration date
- Exception process: Track exceptions in technical debt backlog with quarterly review