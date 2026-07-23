# Standardize Async Function Signatures for Logging-Instrumented Concurrent Operations: Async Functions Handling

These rules are ALWAYS ACTIVE for all async functions that perform I/O operations, external service calls, or state mutations requiring observability across Discord adapters, MCP services, and agent nodes.

### Rules

- **R-ASYNC-001** SHOULD: Async functions handling batch operations (submit_batch_tasks, batch event processing) SHOULD log summary statistics including success/failure counts and execution duration.

### Verify

```bash
# Verify Discord adapter async functions have logging.getLogger initialization
grep -r 'async def' monorepo/tlt/adapters/discord_adapter --include='*.py' | xargs -I {} sh -c 'grep -L "logging.getLogger" $(echo {} | cut -d: -f1)' | wc -l

# Verify service and agent async functions import loguru logger
grep -r 'async def' monorepo/tlt/mcp_services monorepo/tlt/services monorepo/tlt/agents --include='*.py' | xargs -I {} sh -c 'grep -L "from loguru import logger" $(echo {} | cut -d: -f1)' | wc -l

# Verify exception handlers log errors with context
grep -r 'except.*:' monorepo/tlt --include='*.py' -A 3 | grep -c 'logger\.(error\|exception)'
```

**Accept when:**
- All async functions in discord_adapter that perform I/O operations contain logging.getLogger(__name__) initialization and log at entry/error boundaries
- All async functions in mcp_services, tlt_service, and agents that perform I/O operations import loguru logger and log with structured context
- Exception handlers in async functions log errors with correlation IDs (guild_id, event_id, task_id) before propagating or returning error responses
- Batch operation async functions log summary statistics with success/failure counts and execution duration

<enforcement>
Clause Code MUST NOT skip or defer verification. All async functions performing I/O operations MUST be instrumented with appropriate logging initialization and error context before merge.
</enforcement>