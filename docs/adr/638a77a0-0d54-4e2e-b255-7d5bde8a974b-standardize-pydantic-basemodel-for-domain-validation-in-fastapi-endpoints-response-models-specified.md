# Standardize Pydantic BaseModel for Domain Validation in FastAPI Endpoints: Response Models Specified

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Activation

This ADR is always active for all FastAPI endpoint implementations requiring request/response validation.

## Context

- FastAPI endpoints across tlt_service and discord_adapter require structured request/response validation to ensure type safety and API contract enforcement
- Multiple service modules (event_manager_clean.py, monitor.py, reminder.py) independently adopted Pydantic BaseModel for domain validation, indicating organic convergence on this pattern
- Async endpoint handlers require validation models that integrate seamlessly with FastAPI's dependency injection and automatic OpenAPI schema generation
- Domain models must support both request validation (input sanitization) and response serialization (output contracts) within the same validation framework
- The codebase demonstrates consistent use of BaseModel subclasses (TaskResponse, ReminderCreate, ReminderResponse, TaskStatusResponse, ServiceStatusResponse, TaskListResponse) across HTTP boundaries

## Problem Statement

FastAPI endpoints require a consistent approach to domain validation that ensures type safety, automatic request/response validation, OpenAPI schema generation, and clear API contracts across multiple services and adapters without introducing validation logic duplication or runtime type errors.

## Decision

1. MUST: Response models MUST be specified in router decorators using response_model parameter for automatic serialization and schema generation

## Policy Block

- MUST Response models MUST be specified in router decorators using response_model parameter for automatic serialization and schema generation

In scope:
- All FastAPI router endpoints in tlt_service and adapter modules
- Request body validation for POST, PUT, PATCH operations
- Response serialization for all HTTP methods
- Health check endpoints returning structured status objects
- Batch operation endpoints with list-based request/response models

Out of scope:
- Internal function signatures not exposed via HTTP endpoints
- Database model definitions (SQLAlchemy, Tortoise ORM)
- Message queue payloads not directly mapped to HTTP requests
- Logging and debugging output structures

Exceptions:
- EXC-001: Endpoint returns raw file streams, binary data, or streaming responses where BaseModel serialization is not applicable
- EXC-002: Third-party webhook receivers must accept arbitrary JSON payloads that cannot be validated upfront

## Rationale

- Evidence shows consistent adoption across 3 independent modules (event_manager_clean.py, monitor.py, reminder.py) with 91.80% confidence, indicating organic convergence on this validation pattern
- Pydantic BaseModel provides automatic validation, serialization, and OpenAPI schema generation that integrates natively with FastAPI's async endpoint handlers
- Type-safe domain models prevent runtime validation errors and enable IDE autocomplete, reducing debugging time and improving developer experience
- Explicit response_model declarations in router decorators enforce API contracts and enable automatic documentation generation for external clients

## Consequences

Positive:
- Automatic request validation with detailed error messages for malformed input, reducing manual validation code
- Type safety across HTTP boundaries prevents runtime type errors and improves refactoring confidence
- OpenAPI schema generation provides accurate API documentation without manual maintenance
- Consistent validation patterns across services reduce cognitive load and onboarding time for new developers

Negative:
- Additional boilerplate required to define BaseModel classes for each endpoint contract
- Pydantic validation overhead adds latency to request processing (typically 1-5ms per request)
- Complex nested validation rules may require custom validators, increasing model complexity
- Breaking changes to models require coordinated updates across service boundaries and client code

## Alternatives

- Use raw dictionaries with manual validation logic in endpoint handlers (rejected)
  Rejected because: Manual validation is error-prone, lacks type safety, duplicates validation logic across endpoints, and does not generate OpenAPI schemas automatically
  When valid: Never recommended for FastAPI endpoints; only acceptable for internal utility functions
- Use dataclasses with separate validation decorators (rejected)
  Rejected because: Dataclasses lack built-in validation, require additional validation libraries, and do not integrate natively with FastAPI's automatic schema generation
  When valid: Acceptable for internal data structures not exposed via HTTP endpoints
- Use marshmallow schemas for validation and serialization (rejected)
  Rejected because: Marshmallow requires explicit load/dump calls, does not leverage Python type hints, and has less seamless FastAPI integration compared to Pydantic
  When valid: May be considered if migrating from Flask-based services with existing marshmallow schemas

## Risks

- Model drift between services causes validation failures when shared models are updated without coordinated deployment
  Mitigation: Version API endpoints, use semantic versioning for shared model packages, implement backward-compatible changes with Optional fields
  Owner: Engineering team
- Complex validation logic embedded in models reduces testability and increases coupling between domain logic and HTTP layer
  Mitigation: Keep validation models focused on structure and types; implement business logic validation in separate service layer functions
  Owner: Engineering team
- Pydantic version upgrades may introduce breaking changes to validation behavior or serialization output
  Mitigation: Pin Pydantic major version in requirements, test validation behavior in CI, review Pydantic changelog before upgrades
  Owner: Engineering team

## Implementation Notes

- Import BaseModel from pydantic and define validation classes immediately before or after router definition for clarity
- Use FastAPI's Body(..., description='...') for request parameters to enhance OpenAPI documentation
- Leverage Pydantic's Field() for additional validation constraints (min_length, max_length, regex patterns)
- For list-based responses, use List[ModelClass] type hints to ensure proper validation of collection items
- Include docstrings in BaseModel classes to populate OpenAPI schema descriptions automatically

## Continuation Context


Verify commands:
- grep -r 'class.*BaseModel' monorepo/tlt/services monorepo/tlt/adapters --include='*.py' | wc -l
- grep -r '@router\.(post|get|put|patch|delete)' monorepo/tlt/services monorepo/tlt/adapters --include='*.py' -A 5 | grep -c 'response_model='
- python -m pytest tests/ -k validation -v --tb=short

Accept when:
- All FastAPI endpoints in tlt_service and adapters define request/response models as Pydantic BaseModel subclasses
- Grep verification shows response_model parameter usage in at least 80% of router decorators
- Validation test suite passes with 100% success rate for all defined models

## Enforcement

- Verified by: Pre-commit hooks run mypy type checking to detect untyped endpoint signatures
- Verified by: CI pipeline executes pytest validation tests for all BaseModel classes
- Verified by: Code review checklist requires verification of response_model declarations in router decorators
- Violation handling: CI build fails if mypy detects untyped endpoint parameters or return values
- Violation handling: Code review blocks merge if endpoints lack BaseModel validation or response_model declarations
- Violation handling: Runtime validation errors are logged with ERROR level and trigger alerting for investigation
- Exception process: Developer documents exception rationale in endpoint docstring with ADR reference
- Exception process: Tech lead or security team reviews exception request based on policy exception criteria
- Exception process: Approved exceptions are recorded in architecture decision log with expiration date for review