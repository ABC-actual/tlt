# Enforce Pydantic BaseModel Validation for Internal API Input Contracts: Internal Endpoints That

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Activation

This ADR is always active for all internal API endpoints that accept structured input data.

## Context

- Internal APIs across guild_manager, ambient_event_agent, discord_adapter, and tlt_service accept structured input from multiple sources including HTTP requests, CloudEvents, and inter-service calls
- Input validation requirements span diverse data types including guild registrations, event contexts, reminder schedules, task submissions, and service monitoring requests
- Services use FastAPI framework with Pydantic BaseModel classes to define request schemas and enforce type safety at API boundaries
- Manual validation using dict.get() patterns coexists with Pydantic validation, creating inconsistent input handling across endpoints
- The codebase demonstrates a pattern of defining explicit schema classes (ReminderCreate, TaskResponse, CloudEventContext, etc.) for structured validation rather than accepting arbitrary dictionaries
- Services require runtime validation to prevent malformed data from propagating through agent task lifecycles, event processing pipelines, and guild management operations

## Problem Statement

Internal APIs must validate input data consistently to prevent type errors, missing required fields, and invalid data from entering service logic. Without enforced validation contracts, services risk runtime failures, data corruption, and difficult-to-debug errors when processing requests from adapters, agents, and external clients. The current mix of Pydantic validation and manual dict.get() patterns creates validation gaps and maintenance burden.

## Decision

1. MUST: All internal API endpoints that accept structured input data MUST define input contracts using Pydantic BaseModel classes with explicit field types and constraints

## Policy Block

- MUST All internal API endpoints that accept structured input data MUST define input contracts using Pydantic BaseModel classes with explicit field types and constraints

In scope:
- All FastAPI router endpoints accepting POST, PUT, PATCH request bodies
- CloudEvent processing endpoints that parse event data structures
- Task submission endpoints that accept task_type, data, and priority parameters
- Guild management endpoints for registration, deregistration, and settings updates
- Reminder creation and scheduling endpoints
- Event context structures including DiscordContext, TimerContext, EventContext, and CloudEventContext

Out of scope:
- Simple GET endpoints that only accept path or query parameters
- Health check endpoints that return static status information
- Internal helper functions that process already-validated data
- File I/O operations reading configuration files (may use json.load for config parsing)
- Database query results that are transformed into response models

Exceptions:
- EXC-001: Legacy endpoints must maintain backward compatibility with existing clients that send unstructured data
- EXC-002: Proxy or passthrough endpoints that forward raw data without processing

## Rationale

- Evidence shows 6 files across 4 services consistently define Pydantic BaseModel classes (TaskResponse, ReminderCreate, CloudEventContext, EventContext, DiscordContext, TimerContext, IncomingEvent, ServiceStatusResponse, TaskListResponse) for input validation
- FastAPI framework integration with Pydantic provides automatic validation, serialization, and OpenAPI documentation generation, reducing manual validation code
- Observed pattern of dict.get() usage alongside Pydantic models indicates incomplete adoption, creating validation gaps where malformed data can bypass type checking
- Declarative validation contracts improve maintainability by centralizing validation logic in schema definitions rather than scattering checks across handler functions

## Consequences

Positive:
- Type safety enforced at API boundaries prevents invalid data from entering service logic and causing runtime errors
- Automatic validation error responses with detailed field-level error messages improve client debugging experience
- OpenAPI schema generation from Pydantic models provides accurate API documentation without manual maintenance
- Reduced boilerplate validation code in route handlers improves code readability and reduces maintenance burden
- Consistent validation patterns across services simplify onboarding and reduce cognitive load for developers

Negative:
- Pydantic model definitions add upfront development effort and require schema evolution planning for breaking changes
- Strict validation may reject requests from legacy clients that send extra fields or use different field names, requiring migration coordination
- Performance overhead from Pydantic validation may impact high-throughput endpoints (though typically negligible for internal APIs)
- Complex nested validation logic may require custom validators, increasing model complexity

## Alternatives

- Continue using manual dict.get() validation with explicit type checking and error handling in route handlers (rejected)
  Rejected because: Manual validation scatters validation logic across handlers, increases boilerplate code, provides inconsistent error messages, and lacks automatic OpenAPI documentation generation
  When valid: Only for simple endpoints with 1-2 optional parameters where Pydantic overhead is unjustified
- Use dataclasses with manual validation instead of Pydantic BaseModel (rejected)
  Rejected because: Dataclasses lack automatic validation, FastAPI integration, and serialization capabilities that Pydantic provides; would require reimplementing validation logic
  When valid: For internal data structures that never cross API boundaries and don't require validation
- Adopt JSON Schema validation with separate schema files (rejected)
  Rejected because: Separates schema definitions from Python type hints, requires maintaining parallel validation logic, and lacks FastAPI's native integration with Pydantic
  When valid: When schema must be shared across multiple non-Python services or generated from external specifications

## Risks

- Existing clients may break if strict validation is enforced on endpoints currently accepting loosely-typed data
  Mitigation: Audit existing endpoints for dict.get() patterns, add Pydantic models with permissive defaults initially, then tighten validation incrementally with client coordination
  Owner: Service owners and API consumers
- Schema evolution may introduce breaking changes requiring coordinated deployments across services
  Mitigation: Use optional fields with defaults for new fields, maintain backward compatibility for one release cycle, document breaking changes in API changelog
  Owner: Engineering team
- Complex nested validation logic may become difficult to maintain and test
  Mitigation: Keep Pydantic models focused on structural validation, move complex business logic validation to service layer with explicit unit tests
  Owner: Engineering team

## Implementation Notes

- Start by identifying all FastAPI route handlers that accept Dict[str, Any] or use dict.get() for input validation
- Create Pydantic BaseModel classes for each distinct input structure, using existing validation logic to inform field constraints
- Replace dict.get() patterns with Pydantic model parameters in route handler signatures, letting FastAPI handle validation automatically
- Add response_model parameters to route decorators to enforce output validation and generate accurate OpenAPI schemas
- Use Field(default_factory=dict) for mutable defaults like empty dictionaries and lists to avoid shared state bugs
- Test validation behavior with invalid inputs to ensure error messages are clear and actionable for API consumers

## Continuation Context


Verify commands:
- grep -r 'async def.*Dict\[str, Any\]' --include='*.py' monorepo/tlt/services monorepo/tlt/adapters monorepo/tlt/agents monorepo/tlt/mcp_services | grep -E '(post|put|patch)' || echo 'No Dict[str, Any] in POST/PUT/PATCH handlers'
- grep -r 'class.*BaseModel' --include='*.py' monorepo/tlt | wc -l
- grep -r '\.get\(' --include='*.py' monorepo/tlt/services monorepo/tlt/adapters | grep -v 'config' | grep -v '#' | wc -l

Accept when:
- All FastAPI POST/PUT/PATCH route handlers accept Pydantic BaseModel parameters instead of Dict[str, Any]
- Grep for dict.get() in route handlers returns zero results (excluding configuration parsing)
- All API endpoints have corresponding Pydantic request and response models defined
- OpenAPI schema generated by FastAPI includes complete type information for all endpoints

## Enforcement

- Verified by: Code review checklist requiring Pydantic models for all new API endpoints
- Verified by: Automated grep checks in CI pipeline detecting Dict[str, Any] in route handler signatures
- Verified by: OpenAPI schema validation in integration tests ensuring all endpoints have documented request/response models
- Violation handling: CI pipeline fails if new endpoints use Dict[str, Any] without documented exception
- Violation handling: Code review blocks merge if validation logic uses dict.get() instead of Pydantic models
- Violation handling: Architecture review required for any exception requests with documented justification
- Exception process: Submit exception request documenting the endpoint, reason Pydantic cannot be used, and alternative validation approach
- Exception process: Architecture review team evaluates exception against policy scope and alternatives
- Exception process: Approved exceptions documented in ADR with timeline for remediation if temporary