# Standardize Async Function Signatures for Logging-Instrumented Concurrent Operations: Async Functions Services

These rules are ALWAYS ACTIVE for all async functions that perform I/O operations, external service calls, or state mutations requiring observability across Discord adapters, MCP services, and agent nodes.

### Rules

- **R-ASYNC-001** MUST: Async functions in services and agents MUST use loguru logger (from loguru import logger) for structured logging.
- **R-ASYNC-002** MUST: Discord adapter async functions MUST initialize logger with logging.getLogger(__name__) at module level.
- **R-ASYNC-003** MUST: All async functions performing external API calls or state mutations MUST wrap calls in try/except blocks with logger.error calls that include full context before re-raising or returning error responses.
- **R-ASYNC-004** MUST: All log messages in async functions MUST include correlation IDs: guild_id for guild-scoped operations, event_id for event workflows, task_id for batch operations, user_id for user actions.
- **R-ASYNC-005** SHOULD: Batch operations SHOULD log summary statistics with counts of successful and failed operations.

### Verify

```bash
# Verify Discord adapter async functions have logging.getLogger initialization
grep -r 'async def' monorepo/tlt/adapters/discord_adapter --include='*.py' | xargs -I {} sh -c 'grep -L "logging.getLogger" $(echo {} | cut -d: -f1)' | wc -l

# Verify service and agent async functions import loguru logger
grep -r 'async def' monorepo/tlt/mcp_services monorepo/tlt/services monorepo/tlt/agents --include='*.py' | xargs -I {} sh -c 'grep -L "from loguru import logger" $(echo {} | cut -d: -f1)' | wc -l

# Verify exception handlers log errors with logger
grep -r 'except.*:' monorepo/tlt --include='*.py' -A 3 | grep -c 'logger\.(error\|exception)'
```

**Accept when:**
- All async functions in discord_adapter that perform I/O operations contain logging.getLogger(__name__) initialization and log at entry/error boundaries
- All async functions in mcp_services, tlt_service, and agents that perform I/O operations import loguru logger and log with structured context
- Exception handlers in async functions log errors with correlation IDs (guild_id, event_id, task_id) before propagating or returning error responses
- All async functions performing external API calls include try/except blocks with logger.error calls containing full context
- Batch operation async functions log summary statistics with operation counts

<enforcement>
Claude Code MUST NOT skip or defer verification. All async functions in scope MUST be checked for proper logger initialization and error logging before code is considered compliant.
</enforcement>