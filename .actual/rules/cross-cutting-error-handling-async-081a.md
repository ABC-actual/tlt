# Standardize Async Function Signatures for Logging-Instrumented Concurrent Operations: Error Handling Async

These rules are ALWAYS ACTIVE for all async functions that perform I/O operations, external service calls, or state mutations requiring observability across Discord adapters, MCP services, FastAPI route handlers, and agent nodes.

### Rules

- **R-ASYNC-ERR-001** MUST: Error handling in async functions MUST log exceptions with full context (task_id, guild_id, event_id, user_id) before propagating or returning error responses.
- **R-ASYNC-ERR-002** MUST: Discord adapter async functions MUST initialize logger with `logger = logging.getLogger(__name__)` at module level and use `logger.info/error` in function bodies.
- **R-ASYNC-ERR-003** MUST: Service and agent async functions MUST import loguru with `from loguru import logger` and log with structured context including correlation IDs.
- **R-ASYNC-ERR-004** MUST: All log messages in async functions MUST include correlation IDs: guild_id for guild-scoped operations, event_id for event workflows, task_id for batch operations, user_id for user actions.
- **R-ASYNC-ERR-005** MUST: External API calls and service method calls MUST be wrapped in try/except blocks with logger.error calls that include full context before re-raising or returning error responses.
- **R-ASYNC-ERR-006** SHOULD: Batch operations SHOULD log summary statistics with counts of successful and failed operations.

### Verify

```bash
# Verify Discord adapter async functions have logging.getLogger initialization
grep -r 'async def' monorepo/tlt/adapters/discord_adapter --include='*.py' | xargs -I {} sh -c 'grep -L "logging.getLogger" $(echo {} | cut -d: -f1)' | wc -l

# Verify service/agent async functions import loguru logger
grep -r 'async def' monorepo/tlt/mcp_services monorepo/tlt/services monorepo/tlt/agents --include='*.py' | xargs -I {} sh -c 'grep -L "from loguru import logger" $(echo {} | cut -d: -f1)' | wc -l

# Verify exception handlers log errors with logger calls
grep -r 'except.*:' monorepo/tlt --include='*.py' -A 3 | grep -c 'logger\.(error\|exception)'
```

**Accept when:**
- All async functions in discord_adapter that perform I/O operations contain `logging.getLogger(__name__)` initialization and log at entry/error boundaries
- All async functions in mcp_services, tlt_service, and agents that perform I/O operations import loguru logger and log with structured context
- Exception handlers in async functions log errors with correlation IDs (guild_id, event_id, task_id) before propagating or returning error responses
- All external API calls are wrapped in try/except blocks with logger.error calls including full context
- Batch operation endpoints log summary statistics with successful and failed operation counts

<enforcement>
Claude Code MUST NOT skip or defer verification. All async functions performing I/O operations MUST be instrumented with appropriate logging initialization and error context logging before code review approval.
</enforcement>