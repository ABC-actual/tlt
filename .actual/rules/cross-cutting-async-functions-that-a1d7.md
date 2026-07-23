# Standardize Async Function Signatures for Logging-Instrumented Concurrent Operations: Async Functions That

These rules are ALWAYS ACTIVE for all async functions that perform I/O operations, external service calls, or state mutations requiring observability across Discord adapters, MCP services, and agent nodes.

### Rules

- **R-ASYNC-001** SHOULD: Async functions that interact with external APIs (Discord interaction.response, guild data persistence) SHOULD log request/response metadata for traceability.
- **R-ASYNC-002** MUST: Discord adapter async functions MUST initialize logger with `logger = logging.getLogger(__name__)` at module level and use `logger.info/error` in function bodies.
- **R-ASYNC-003** MUST: Service and agent async functions MUST import loguru with `from loguru import logger` and use structured context logging: `logger.info(f'Task submitted: {task_id}', task_id=task_id, guild_id=guild_id)`.
- **R-ASYNC-004** MUST: All log messages MUST include correlation IDs: `guild_id` for guild-scoped operations, `event_id` for event workflows, `task_id` for batch operations, `user_id` for user actions.
- **R-ASYNC-005** MUST: External API calls (interaction.response.send_message, service method calls) MUST be wrapped in try/except blocks with `logger.error` calls that include full context before re-raising or returning error responses.
- **R-ASYNC-006** SHOULD: Batch operations (submit_batch_tasks) SHOULD log summary statistics: `logger.info(f'Batch submitted: {len(submitted_tasks)} successful, {len(failed_tasks)} failed')`.

### Verify

```bash
# Verify Discord adapter async functions have logging.getLogger initialization
grep -r 'async def' monorepo/tlt/adapters/discord_adapter --include='*.py' | xargs -I {} sh -c 'grep -L "logging.getLogger" $(echo {} | cut -d: -f1)' | wc -l

# Verify service/agent async functions import loguru logger
grep -r 'async def' monorepo/tlt/mcp_services monorepo/tlt/services monorepo/tlt/agents --include='*.py' | xargs -I {} sh -c 'grep -L "from loguru import logger" $(echo {} | cut -d: -f1)' | wc -l

# Verify exception handlers log errors with correlation context
grep -r 'except.*:' monorepo/tlt --include='*.py' -A 3 | grep -c 'logger\.(error\|exception)'
```

**Accept when:**
- All async functions in discord_adapter that perform I/O operations contain `logging.getLogger(__name__)` initialization and log at entry/error boundaries.
- All async functions in mcp_services, tlt_service, and agents that perform I/O operations import loguru logger and log with structured context.
- Exception handlers in async functions log errors with correlation IDs (guild_id, event_id, task_id) before propagating or returning error responses.
- Batch operation summary statistics are logged with counts of successful and failed tasks.

<enforcement>
Clause Code MUST NOT skip or defer verification. All async functions performing I/O operations MUST satisfy logging requirements before merge. CI pipeline checks using grep patterns MUST verify logging presence. Code review MUST block merge if async functions lack required logger initialization or error logging with correlation context.
</enforcement>