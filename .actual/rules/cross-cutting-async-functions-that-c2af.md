# Standardize Async Function Signatures for Logging-Instrumented Concurrent Operations: Async Functions That

These rules are ALWAYS ACTIVE for all async functions that perform I/O operations, external service calls, or state mutations requiring observability across adapters, services, and agents.

### Rules

- **R-ASYNC-001** MUST: All async functions that perform I/O operations, external service calls, or state mutations MUST be instrumented with logger calls at entry, exit, and error boundaries.
- **R-ASYNC-002** MUST: Discord adapter async functions MUST initialize logger with `logger = logging.getLogger(__name__)` at module level and use `logger.info/error` in function bodies.
- **R-ASYNC-003** MUST: Service and agent async functions MUST import loguru with `from loguru import logger` and use `logger.info/error` with structured context including correlation IDs.
- **R-ASYNC-004** MUST: All log messages MUST include correlation IDs: `guild_id` for guild-scoped operations, `event_id` for event workflows, `task_id` for batch operations, `user_id` for user actions.
- **R-ASYNC-005** MUST: External API calls and service method calls MUST be wrapped in try/except blocks with `logger.error` calls that include full context before re-raising or returning error responses.
- **R-ASYNC-006** SHOULD: Batch operations MUST log summary statistics with counts of successful and failed operations.

### Verify

```bash
# Verify Discord adapter async functions have logging initialization
grep -r 'async def' monorepo/tlt/adapters/discord_adapter --include='*.py' | xargs -I {} sh -c 'grep -L "logging.getLogger" $(echo {} | cut -d: -f1)' | wc -l

# Verify service and agent async functions import loguru
grep -r 'async def' monorepo/tlt/mcp_services monorepo/tlt/services monorepo/tlt/agents --include='*.py' | xargs -I {} sh -c 'grep -L "from loguru import logger" $(echo {} | cut -d: -f1)' | wc -l

# Verify exception handlers log errors
grep -r 'except.*:' monorepo/tlt --include='*.py' -A 3 | grep -c 'logger\.(error\|exception)'
```

**Accept when:**
- All async functions in discord_adapter that perform I/O operations contain `logging.getLogger(__name__)` initialization and log at entry/error boundaries
- All async functions in mcp_services, tlt_service, and agents that perform I/O operations import loguru logger and log with structured context
- Exception handlers in async functions log errors with correlation IDs (guild_id, event_id, task_id) before propagating or returning error responses
- All new async functions performing I/O operations include logger initialization and entry/exit/error logging

<enforcement>
Claude Code MUST NOT skip or defer verification of logging instrumentation in async functions. All async functions performing I/O operations, external service calls, or state mutations MUST be verified to contain appropriate logger initialization and instrumentation before code is accepted.
</enforcement>