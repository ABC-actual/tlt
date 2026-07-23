# Adopt Pydantic BaseModel for Input Validation in Service Boundaries: Domain Validation Models

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Activation

This ADR is always active for all service boundaries, API contracts, and domain validation models within the monorepo.

## Context

- The monorepo contains multiple MCP services (event_manager, guild_manager, photo_vibe_check, rsvp) and agents (ambient_event_agent) that expose API endpoints and process external input from Discord adapters and CloudEvents.
- Input validation requirements span domain models (EventCreate, RSVPCreate, PhotoSubmission), API request/response contracts (TaskResponse, ServiceStatusResponse), and state management (IncomingEvent, CloudEventContext).
- Services must validate datetime fields, optional fields with defaults, nested dictionaries, enums, and constrained values (e.g., Field(ge=0.0, le=1.0)) across 9 files with consistent patterns.
- The codebase uses FastAPI routers that require structured request/response models with automatic OpenAPI schema generation and runtime validation.
- Without standardized validation, services risk accepting malformed input, inconsistent error handling, and security vulnerabilities from unvalidated user-supplied data.

## Problem Statement

Services and agents require a consistent, type-safe mechanism to validate input at API boundaries, domain model construction, and state transitions. Manual validation is error-prone, lacks schema documentation, and creates inconsistent error responses across services. The system needs declarative validation that integrates with FastAPI, supports complex field constraints, and provides clear validation error messages.

## Decision

1. MUST: Domain validation models (EventCreate, RSVPCreate, PhotoSubmission, etc.) MUST use Pydantic BaseModel with Field() for constraints, defaults, and metadata.

## Policy Block

- MUST Domain validation models (EventCreate, RSVPCreate, PhotoSubmission, etc.) MUST use Pydantic BaseModel with Field() for constraints, defaults, and metadata.

In scope:
- All FastAPI router endpoints in tlt/services/tlt_service/ and tlt/adapters/discord_adapter/
- All MCP service models in tlt/mcp_services/*/models.py
- Agent state models in tlt/agents/*/state/state.py
- Domain validation classes for events, RSVPs, photos, guilds, and reminders
- API request/response contracts (TaskResponse, ServiceStatusResponse, etc.)

Out of scope:
- Internal function parameters within a single module that do not cross service boundaries
- Configuration file parsing where json.load() is immediately validated by a BaseModel
- Test fixtures and mock data that explicitly bypass validation for testing edge cases
- Raw data storage in metadata fields explicitly typed as Dict[str, Any]

Exceptions:
- EXC-001: Legacy integration points require raw dictionary access for backward compatibility during migration period

## Rationale

- Evidence shows 9 files consistently using Pydantic BaseModel for validation across event_manager, guild_manager, photo_vibe_check, rsvp services, and ambient_event_agent with 91.96% confidence.
- FastAPI natively integrates with Pydantic models for automatic request validation, response serialization, and OpenAPI schema generation, reducing boilerplate code.
- Field-level constraints (ge, le, default_factory) provide declarative validation that is self-documenting and generates clear error messages with field-specific details.
- Type annotations enable static analysis tools (mypy, pyright) to catch type errors at development time before runtime failures occur.

## Consequences

Positive:
- Automatic validation at API boundaries prevents malformed data from entering services, reducing defensive programming and error handling code.
- Consistent validation error responses across all services with field-level error details improve API usability and debugging.
- OpenAPI schema generation from Pydantic models provides accurate, always-synchronized API documentation.
- Type safety enables IDE autocomplete, refactoring tools, and static analysis to catch errors during development.

Negative:
- Pydantic adds runtime overhead for validation and serialization compared to raw dictionaries, though typically negligible for API workloads.
- Complex validation logic (cross-field dependencies, async validation) requires custom validators, increasing model complexity.
- Pydantic version upgrades may introduce breaking changes requiring model updates across multiple services.
- Over-reliance on Pydantic couples the codebase to a specific validation library, making future migration costly.

## Alternatives

- Use dataclasses with manual validation functions for each field (rejected)
  Rejected because: Requires writing repetitive validation code, lacks FastAPI integration, and does not generate OpenAPI schemas automatically.
  When valid: For internal data structures that never cross service boundaries and do not require validation.
- Use marshmallow schemas for validation and serialization (rejected)
  Rejected because: Marshmallow separates schema definition from data classes, requiring duplicate definitions. Pydantic's integration with FastAPI is superior.
  When valid: When migrating from Flask applications that already use marshmallow extensively.
- Use attrs with validators for immutable data classes (rejected)
  Rejected because: Attrs lacks native FastAPI integration and requires additional serialization logic. Pydantic provides better ergonomics for API models.
  When valid: For internal domain models where immutability is critical and API integration is not required.

## Risks

- Pydantic v2 migration introduces breaking changes in Field syntax, validators, and serialization behavior affecting all 9+ files.
  Mitigation: Pin Pydantic version in requirements.txt, create migration guide, and allocate dedicated sprint for coordinated upgrade across services.
  Owner: Platform Engineering Team
- Complex nested models with circular references or recursive structures may cause validation performance degradation or stack overflow.
  Mitigation: Use ForwardRef for circular dependencies, implement lazy validation for deep structures, and add performance tests for large payloads.
  Owner: Service Owners
- Overly strict validation may reject valid edge cases, causing production incidents when legitimate requests are blocked.
  Mitigation: Implement comprehensive test coverage for boundary conditions, use SHOULD instead of MUST for non-critical constraints, and monitor validation error rates.
  Owner: Engineering Team

## Implementation Notes

- Import BaseModel from pydantic and use type annotations from typing module (Optional, Dict, List, Any) for all field definitions.
- Use Field(default_factory=dict) for mutable defaults (lists, dicts) to avoid shared state bugs across instances.
- For datetime fields requiring timezone awareness, use Field(default_factory=lambda: datetime.now(timezone.utc)) rather than default=datetime.now().
- Define enums as class EventStatus(str, Enum) to ensure JSON serialization compatibility and string comparison support.
- Group related models in dedicated models.py files per service (e.g., tlt/mcp_services/event_manager/models.py) for clear ownership and imports.

## Continuation Context


Verify commands:
- grep -r 'class.*BaseModel' monorepo/tlt/mcp_services/*/models.py monorepo/tlt/services/tlt_service/*.py monorepo/tlt/agents/*/state/*.py | wc -l
- grep -r 'Field(default_factory=' monorepo/tlt/mcp_services/*/models.py | grep -E '(dict|list|lambda)' | wc -l
- python -c 'from pydantic import BaseModel; from tlt.mcp_services.event_manager.models import EventCreate; assert issubclass(EventCreate, BaseModel)'

Accept when:
- All API request/response models in services and adapters inherit from pydantic.BaseModel with explicit type annotations.
- Datetime fields use Field(default_factory=...) with timezone-aware defaults, and optional fields have explicit None or default_factory values.
- Grep commands confirm presence of BaseModel inheritance and Field(default_factory=...) patterns across at least 9 model files.

## Enforcement

- Verified by: Pre-commit hooks run mypy type checking to verify BaseModel usage and type annotation completeness.
- Verified by: CI pipeline includes pytest tests that instantiate models with invalid data and assert ValidationError is raised.
- Verified by: Code review checklist requires verification that new API endpoints use Pydantic models for request/response.
- Violation handling: CI build fails if mypy detects missing type annotations or invalid BaseModel usage.
- Violation handling: Code review blocks merge if API endpoints accept raw Dict[str, Any] without BaseModel wrapper.
- Violation handling: Runtime validation errors return 422 Unprocessable Entity with detailed field-level error messages to clients.
- Exception process: Request exception via architecture review with justification for why Pydantic validation is not applicable.
- Exception process: Document exception in code with EXC-001 reference, migration plan, and target completion date.
- Exception process: Track exceptions in architecture decision log and review quarterly for migration opportunities.