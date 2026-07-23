# Standardize Async Function Signatures for Logging-Instrumented Concurrent Operations: Async Functions Handling

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Activation

This ADR is always active for all async functions that perform I/O operations, external service calls, or state mutations requiring observability.

## Context

- The codebase contains multiple async handlers and service methods (handle_command, submit_batch_tasks, register_guild, submit_photo_dm, execute) that coordinate concurrent operations across Discord adapters, MCP services, and agent nodes
- Logging is implemented using two distinct libraries: the standard library logging module (logging.getLogger(__name__)) in Discord adapters and loguru (from loguru import logger) in services and agents
- Async functions interact with external systems (Discord API via interaction.response.send_message, guild data persistence, photo processing services) requiring structured error handling and observability
- The pattern emerges across 7 files spanning adapters (discord_adapter), services (tlt_service, mcp_services), and agents (ambient_event_agent), indicating a system-wide architectural concern
- Concurrent operations include batch task submission, event management, guild registration, photo processing, and Discord interaction handling, all requiring coordinated logging for debugging and operational visibility

## Problem Statement

Async functions performing concurrent operations across service boundaries lack a consistent approach to logging initialization, error propagation, and observability instrumentation, creating gaps in operational visibility and making it difficult to trace execution flow across Discord adapters, MCP services, and agent workflows.

## Decision

1. SHOULD: Async functions handling batch operations (submit_batch_tasks, batch event processing) SHOULD log summary statistics including success/failure counts and execution duration

## Policy Block

- SHOULD Async functions handling batch operations (submit_batch_tasks, batch event processing) SHOULD log summary statistics including success/failure counts and execution duration

In scope:
- All async functions in tlt.adapters.discord_adapter.commands
- All async functions in tlt.mcp_services (guild_manager, photo_vibe_check)
- All async functions in tlt.services.tlt_service (event_manager, batch endpoints)
- All async functions in tlt.agents (ambient_event_agent nodes)
- FastAPI route handlers decorated with @router.post, @router.get, @router.delete
- Discord bot event handlers (on_ready, on_guild_join, setup_hook)
- Service methods performing external I/O (register_guild, submit_photo, process_genz_vibe_check)

Out of scope:
- Synchronous utility functions that do not perform I/O
- Pure data transformation functions without side effects
- Pydantic model validators and property methods
- Type definitions and protocol classes
- Test fixtures and mock implementations

Exceptions:
- EXC-001: Performance-critical hot paths where logging overhead exceeds 5% of execution time
- EXC-002: Third-party library integration where logging is handled by the library's own instrumentation

## Rationale

- The evidence shows 7 files across adapters, services, and agents all implementing async functions with logging, indicating an established pattern that requires standardization to prevent divergence
- Two distinct logging libraries (logging and loguru) are already in use with clear boundaries: logging for Discord adapters (closer to external API) and loguru for internal services (richer structured logging), suggesting intentional separation of concerns
- Async functions coordinate operations across service boundaries (Discord API, guild persistence, photo processing, batch task management) where distributed tracing and error correlation are critical for debugging
- The pattern's 91.53% confidence across 7 files with paradigm.concurrency_model facet indicates this is a stable architectural decision rather than ad-hoc implementation

## Consequences

Positive:
- Consistent logging patterns across async boundaries enable end-to-end tracing of requests from Discord interactions through service layers to agent execution
- Dual logging strategy (logging for adapters, loguru for services) provides appropriate observability granularity at each architectural layer
- Structured metadata (guild_id, event_id, task_id) in log messages enables correlation and aggregation for operational dashboards
- Standardized error logging with full context reduces mean time to resolution for production incidents

Negative:
- Maintaining two logging libraries increases dependency footprint and requires developers to remember which library to use in each layer
- Logging overhead in high-frequency async operations (batch processing, photo submissions) may impact latency if not carefully managed
- Inconsistent log formats between logging and loguru complicate centralized log aggregation and parsing
- Developers must manually ensure context propagation (guild_id, event_id) across async call chains, increasing cognitive load

## Alternatives

- Standardize on a single logging library (loguru) across all layers including Discord adapters (rejected)
  Rejected because: Discord adapters already use standard library logging extensively, and migration would require refactoring all adapter code without clear operational benefit since adapter logging needs are simpler than service-layer structured logging
  When valid: In a greenfield project or during a major refactoring where adapter code is being rewritten
- Implement OpenTelemetry tracing spans instead of manual logging for async function boundaries (deferred)
  Rejected because: OpenTelemetry would provide superior distributed tracing but requires infrastructure setup (collector, backend) and instrumentation migration that is not justified by current operational pain points
  When valid: When the system scales beyond 10 services or when distributed tracing becomes a critical operational requirement
- Use Python decorators to automatically instrument all async functions with entry/exit logging (deferred)
  Rejected because: Decorator-based instrumentation would reduce boilerplate but the current pattern shows intentional selective logging (not all async functions are logged), suggesting context-specific logging is preferred
  When valid: If code review reveals that >80% of async functions require identical logging patterns

## Risks

- Log volume from high-frequency async operations (batch task submission, photo processing) may overwhelm log storage or impact performance
  Mitigation: Implement log level configuration per module, use sampling for high-frequency operations, and establish log retention policies with automated archival
  Owner: Platform Engineering Team
- Context loss when async functions spawn concurrent tasks without propagating correlation IDs (guild_id, event_id, task_id)
  Mitigation: Establish context propagation patterns using contextvars or explicit parameter passing, document in async function guidelines, enforce in code review
  Owner: Engineering Team
- Inconsistent log formats between logging and loguru complicate centralized observability tooling and alerting
  Mitigation: Configure both libraries to emit JSON-structured logs with common fields (timestamp, level, message, context), implement log normalization in aggregation pipeline
  Owner: DevOps Team

## Implementation Notes

- For Discord adapter async functions, initialize logger with: logger = logging.getLogger(__name__) at module level, then use logger.info/error in function bodies
- For service and agent async functions, import loguru with: from loguru import logger, then use logger.info/error with structured context: logger.info(f'Task submitted: {task_id}', task_id=task_id, guild_id=guild_id)
- Include correlation IDs in all log messages: guild_id for guild-scoped operations, event_id for event workflows, task_id for batch operations, user_id for user actions
- Wrap external API calls (interaction.response.send_message, service method calls) in try/except blocks with logger.error calls that include full context before re-raising or returning error responses
- For batch operations (submit_batch_tasks), log summary statistics: logger.info(f'Batch submitted: {len(submitted_tasks)} successful, {len(failed_tasks)} failed')

## Continuation Context


Verify commands:
- grep -r 'async def' monorepo/tlt/adapters/discord_adapter --include='*.py' | xargs -I {} sh -c 'grep -L "logging.getLogger" $(echo {} | cut -d: -f1)' | wc -l
- grep -r 'async def' monorepo/tlt/mcp_services monorepo/tlt/services monorepo/tlt/agents --include='*.py' | xargs -I {} sh -c 'grep -L "from loguru import logger" $(echo {} | cut -d: -f1)' | wc -l
- grep -r 'except.*:' monorepo/tlt --include='*.py' -A 3 | grep -c 'logger\.(error\|exception)'

Accept when:
- All async functions in discord_adapter that perform I/O operations contain logging.getLogger(__name__) initialization and log at entry/error boundaries
- All async functions in mcp_services, tlt_service, and agents that perform I/O operations import loguru logger and log with structured context
- Exception handlers in async functions log errors with correlation IDs (guild_id, event_id, task_id) before propagating or returning error responses

## Enforcement

- Verified by: Code review checklist requiring logger initialization verification for all new async functions
- Verified by: Static analysis with custom linting rules to detect async functions without logger imports
- Verified by: CI pipeline checks using grep patterns to verify logging presence in async function definitions
- Violation handling: CI build fails if async functions in adapters lack logging.getLogger or services lack loguru import
- Violation handling: Code review blocks merge if async functions performing I/O operations lack entry/error logging
- Violation handling: Quarterly audit of async functions to identify and remediate missing instrumentation
- Exception process: Developer submits exception request with performance benchmarks or third-party library justification
- Exception process: Architecture review evaluates impact on operational visibility and approves/rejects with documentation requirement
- Exception process: Approved exceptions documented in function docstring with rationale and alternative observability approach