# Standardize Async Function Signatures for Logging-Instrumented Concurrent Operations: Async Functions Discord

These rules are ALWAYS ACTIVE for all async functions that perform I/O operations, external service calls, or state mutations requiring observability across Discord adapters, MCP services, and agent nodes.

### Rules

- **R-ACF-001** MUST: Async functions in Discord adapters MUST use `logging.getLogger(__name__)` for logger initialization at module level.
- **R-ACF-002** MUST: Async functions in MCP services, tlt_service, and agents MUST import and use `from loguru import logger` for structured logging.
- **R-ACF-003** MUST: All async functions performing external I/O operations MUST include correlation IDs in log messages (guild_id, event_id, task_id, user_id as applicable).
- **R-ACF-004** MUST: External API calls and service method calls MUST be wrapped in try/except blocks with logger.error calls that include full context before re-raising or returning error responses.
- **R-ACF-005** SHOULD: Batch operations SHOULD log summary statistics including count of successful and failed operations.

### Verify

```bash
# Verify Discord adapter async functions have logging.getLogger initialization
grep -r 'async def' monorepo/tlt/adapters/discord_adapter --include='*.py' | xargs -I {} sh -c 'grep -L "logging.getLogger" $(echo {} | cut -d: -f1)' | wc -l

# Verify service and agent async functions import loguru
grep -r 'async def' monorepo/tlt/mcp_services monorepo/tlt/services monorepo/tlt/agents --include='*.py' | xargs -I {} sh -c 'grep -L "from loguru import logger" $(echo {} | cut -d: -f1)' | wc -l

# Verify exception handlers log errors with context
grep -r 'except.*:' monorepo/tlt --include='*.py' -A 3 | grep -c 'logger\.(error\|exception)'
```

**Accept when:**
- All async functions in discord_adapter that perform I/O operations contain `logging.getLogger(__name__)` initialization and log at entry/error boundaries
- All async functions in mcp_services, tlt_service, and agents that perform I/O operations import loguru logger and log with structured context
- Exception handlers in async functions log errors with correlation IDs (guild_id, event_id, task_id) before propagating or returning error responses
- Batch operation async functions include summary statistics logging for successful and failed operations

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All async functions in scope MUST be checked for proper logger initialization and error logging before code review approval.
</enforcement>