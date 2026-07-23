# Adopt logging.getLogger(__name__) for Real-Time Boundary Logging: Logging Statements Emitted

Status: proposed
Date: 2024-01-15
Deciders: Detection Pipeline (automated)

## Activation

This ADR is ALWAYS ACTIVE for all modules implementing real-time communication boundaries (Discord bot interactions, WebSocket handlers, streaming APIs, or similar asynchronous message-passing interfaces).

## Context

- The monorepo contains Discord adapter modules (bot_manager.py, reminder.py) that coordinate asynchronous real-time communication with external services via discord.py, aiohttp, and asyncio primitives.
- Real-time boundaries such as channel.send(), user.send(), and thread.send() require observable execution traces to diagnose message delivery failures, timing issues, and state synchronization problems across distributed components.
- The codebase uses Python's standard logging module with module-scoped loggers obtained via logging.getLogger(__name__), establishing a consistent namespace hierarchy for log filtering and routing.
- Integration testing patterns (reminder_check_task.start(), HTTP client calls to TLT service endpoints) and runtime configuration from environment variables (TLT_SERVICE_URL, STATE_QUERY_INTERVAL) create operational complexity requiring structured observability.

## Problem Statement

Real-time communication boundaries in asynchronous Python services introduce non-deterministic failure modes, latency variability, and distributed state coordination challenges that are difficult to diagnose without structured, module-scoped logging. Ad-hoc print statements or inconsistent logger instantiation patterns fragment observability and prevent effective log aggregation, filtering, and correlation across service boundaries.

## Decision

1. MUST: Logging statements MUST be emitted at real-time boundary crossings, including message send operations (channel.send, user.send, thread.send), external HTTP client calls, and asynchronous task lifecycle events (start, cancel, exception).

## Policy Block

- MUST Logging statements MUST be emitted at real-time boundary crossings, including message send operations (channel.send, user.send, thread.send), external HTTP client calls, and asynchronous task lifecycle events (start, cancel, exception).

In scope:
- All Python modules in monorepo/tlt/adapters/discord_adapter/
- Any module implementing asyncio-based real-time communication (WebSocket, SSE, gRPC streaming)
- Integration test fixtures that exercise real-time boundaries
- Bot event handlers and lifecycle hooks (setup_hook, on_ready, on_guild_join, on_guild_remove, on_reaction_add)

Out of scope:
- Pure domain logic modules with no I/O or external communication
- Synchronous HTTP request handlers without streaming or long-polling
- Unit tests that mock all external boundaries
- CLI scripts intended for local development debugging only

Exceptions:
- EXC-001: A third-party library or framework mandates a specific logging interface incompatible with Python's standard logging module (e.g., structlog, loguru with custom sinks).

## Rationale

- The evidence shows consistent use of logging.getLogger(__name__) across bot_manager.py and reminder.py, establishing a de facto standard that aligns with Python logging best practices and enables hierarchical logger configuration.
- Real-time boundaries (channel.send, user.send, thread.send) and external client calls (httpx.AsyncClient, TLT service endpoints) represent high-risk failure points where structured logging provides critical diagnostic value for production incidents.
- The pattern supports integration testing workflows (reminder_check_task.start(), state query intervals) by providing observable checkpoints for asynchronous task execution and state synchronization.
- Module-scoped loggers enable runtime log level configuration via environment variables or configuration files without code changes, supporting operational flexibility across development, staging, and production environments.

## Consequences

Positive:
- Consistent logger namespace hierarchy enables targeted log filtering and routing in production log aggregation systems (e.g., filter all discord_adapter.* logs to a dedicated stream).
- Contextual identifiers (user_id, channel_id, message_id) in log statements enable distributed tracing and correlation across service boundaries, reducing mean time to resolution (MTTR) for production incidents.
- Standardized logging at real-time boundaries provides observable checkpoints for integration testing, enabling automated detection of message delivery failures and state synchronization issues.
- Module-scoped logger instantiation via __name__ automatically reflects Python package structure, simplifying log analysis and reducing cognitive overhead for developers navigating unfamiliar code.

Negative:
- Logging overhead at high-frequency real-time boundaries (e.g., logging every Discord message send) may introduce latency or resource contention in high-throughput scenarios, requiring careful log level tuning.
- Excessive contextual identifiers in log messages increase log volume and storage costs, particularly in distributed systems with high message throughput.
- Developers must maintain discipline to include relevant context in log statements; inconsistent logging practices across modules can fragment observability despite standardized logger instantiation.
- The pattern does not enforce structured logging formats (JSON, key-value pairs), potentially limiting integration with modern observability platforms that expect structured data.

## Alternatives

- Use print() statements for debugging and operational logging (rejected)
  Rejected because: Print statements bypass Python's logging infrastructure, preventing runtime log level configuration, log routing, and integration with log aggregation systems. They also pollute stdout, complicating containerized deployments where stdout is captured for orchestration logs.
  When valid: Acceptable only in throwaway debugging scripts or local development experiments not committed to version control.
- Adopt a structured logging library (structlog, python-json-logger) as the standard (deferred)
  Rejected because: While structured logging provides superior integration with modern observability platforms, the existing codebase has established logging.getLogger(__name__) as the standard. Migration would require coordinated refactoring across multiple modules and alignment with observability infrastructure.
  When valid: Should be reconsidered if the organization adopts a centralized observability platform (Datadog, Honeycomb, Elastic) that strongly benefits from structured log ingestion.
- Implement custom logging wrappers or decorators for real-time boundary instrumentation (rejected)
  Rejected because: Custom abstractions introduce maintenance overhead and learning curve for new developers. Python's standard logging module provides sufficient flexibility for the observed use cases, and custom wrappers risk fragmenting logging practices across teams.
  When valid: May be appropriate for cross-cutting concerns like automatic PII redaction or distributed trace context injection, but should extend rather than replace standard logging.

## Risks

- High-frequency logging at real-time boundaries (e.g., every Discord message send) may introduce latency or I/O contention in production, degrading user experience.
  Mitigation: Establish log level guidelines (INFO for lifecycle events, DEBUG for high-frequency operations) and implement asynchronous log handlers (QueueHandler) to decouple logging I/O from critical paths. Monitor logging overhead via profiling in staging environments.
  Owner: Engineering team with observability team consultation
- Inconsistent logging practices across modules (missing context, inconsistent log levels) may fragment observability despite standardized logger instantiation.
  Mitigation: Provide logging guidelines and code examples in developer documentation. Implement linting rules or code review checklists to verify contextual identifiers (user_id, channel_id) are included in real-time boundary logs.
  Owner: Engineering team with architecture review
- Log volume growth from contextual identifiers and real-time boundary logging may increase storage costs and complicate log retention policies.
  Mitigation: Implement log sampling or rate limiting for high-frequency operations. Establish log retention policies with tiered storage (hot/warm/cold) based on log age and criticality. Monitor log volume metrics and adjust log levels dynamically.
  Owner: Observability team with infrastructure team

## Implementation Notes

- Instantiate module-scoped loggers at the top of each Python module: `logger = logging.getLogger(__name__)`. This should be the first non-import statement in the module.
- For real-time boundary operations (channel.send, user.send, external HTTP calls), emit log statements immediately before and after the operation, including relevant identifiers (user_id, channel_id, message_id) and operation outcome (success, exception type).
- Configure logging via environment variables or configuration files (logging.config.dictConfig) to enable runtime log level adjustment without code changes. Avoid hardcoded log levels in production code paths.
- For asynchronous event handlers (on_ready, on_guild_join, on_reaction_add), wrap handler bodies in try-except blocks that log exceptions at ERROR level with full stack traces and contextual state (guild_id, user_id, event type).

## Continuation Context


Verify commands:
- grep -r 'logging\.getLogger(__name__)' monorepo/tlt/adapters/discord_adapter/ | wc -l
- grep -r 'print(' monorepo/tlt/adapters/discord_adapter/*.py | grep -v '#.*print(' | wc -l
- python -m pytest tests/integration/test_discord_adapter.py -v --log-cli-level=DEBUG

Accept when:
- All Python modules in monorepo/tlt/adapters/discord_adapter/ instantiate loggers via logging.getLogger(__name__), with zero instances of direct print() statements in production code paths.
- Real-time boundary operations (channel.send, user.send, thread.send, external HTTP calls) emit log statements with contextual identifiers (user_id, channel_id, message_id) at INFO or DEBUG level.
- Integration tests for Discord adapter modules execute successfully with DEBUG-level logging enabled, producing observable log output for all asynchronous task lifecycle events and real-time boundary crossings.

## Enforcement

- Verified by: Code review checklist verifying logging.getLogger(__name__) instantiation in new modules implementing real-time boundaries
- Verified by: CI pipeline linting rules (flake8, pylint) configured to flag print() statements in production code paths (excluding test fixtures and debug scripts)
- Verified by: Integration test suite execution with DEBUG-level logging enabled, verifying observable log output at real-time boundary crossings
- Violation handling: Pull requests introducing print() statements in production code paths are flagged in code review and require remediation before merge
- Violation handling: Modules implementing real-time boundaries without logging.getLogger(__name__) instantiation are flagged during architecture review and require refactoring
- Violation handling: Production incidents attributed to insufficient logging at real-time boundaries trigger retrospective analysis and ADR amendment if necessary
- Exception process: Request exception via architecture review, providing justification for alternative logging approach (e.g., third-party library constraint, performance requirements)
- Exception process: Document approved exceptions in ADR amendment with rationale, scope, and expiration criteria
- Exception process: Exceptions are reviewed quarterly to assess whether constraints have been resolved and standard approach can be adopted