# Adopt logging.getLogger(__name__) for Real-Time Boundary Logging: Modules Configure Logger

These rules are ALWAYS ACTIVE for all Python modules implementing real-time communication boundaries (Discord bot interactions, WebSocket handlers, streaming APIs, or similar asynchronous message-passing interfaces).

### Rules

- **R-LOG-001** MUST: Instantiate module-scoped loggers at the top of each Python module using `logger = logging.getLogger(__name__)`. This must be the first non-import statement in the module.
- **R-LOG-002** MUST: Emit log statements immediately before and after real-time boundary operations (channel.send, user.send, thread.send, external HTTP calls), including relevant identifiers (user_id, channel_id, message_id) and operation outcome (success, exception type).
- **R-LOG-003** MUST: Wrap asynchronous event handler bodies (on_ready, on_guild_join, on_reaction_add) in try-except blocks that log exceptions at ERROR level with full stack traces and contextual state (guild_id, user_id, event type).
- **R-LOG-004** SHOULD: Configure logging via environment variables or configuration files (logging.config.dictConfig) to enable runtime log level adjustment without code changes. Avoid hardcoded log levels in production code paths.
- **R-LOG-005** MAY: Configure logger-specific handlers or formatters for specialized output requirements (structured JSON logging, external log aggregation), provided the base logger is obtained via logging.getLogger(__name__).
- **R-LOG-006** MUST NOT: Use print() statements in production code paths for operational logging or debugging. Print statements bypass Python's logging infrastructure and prevent runtime log level configuration and log aggregation.

### Verify

```bash
# Count instances of logging.getLogger(__name__) in discord_adapter modules
grep -r 'logging\.getLogger(__name__)' monorepo/tlt/adapters/discord_adapter/ | wc -l

# Count instances of print() statements in production code (excluding comments)
grep -r 'print(' monorepo/tlt/adapters/discord_adapter/*.py | grep -v '#.*print(' | wc -l

# Run integration tests with DEBUG-level logging enabled
python -m pytest tests/integration/test_discord_adapter.py -v --log-cli-level=DEBUG
```

**Accept when:**
- All Python modules in monorepo/tlt/adapters/discord_adapter/ instantiate loggers via logging.getLogger(__name__), with zero instances of direct print() statements in production code paths.
- Real-time boundary operations (channel.send, user.send, thread.send, external HTTP calls) emit log statements with contextual identifiers (user_id, channel_id, message_id) at INFO or DEBUG level.
- Integration tests for Discord adapter modules execute successfully with DEBUG-level logging enabled, producing observable log output for all asynchronous task lifecycle events and real-time boundary crossings.
- Asynchronous event handlers include try-except blocks with ERROR-level logging for exceptions, including full stack traces and contextual state.

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules must be checked during code review and CI pipeline execution. Violations require remediation before merge.
</enforcement>