# Adopt logging.getLogger(__name__) for Real-Time Boundary Logging: Exception Handling Asynchronous

These rules are ALWAYS ACTIVE for all Python modules implementing real-time communication boundaries (Discord bot interactions, WebSocket handlers, streaming APIs, or similar asynchronous message-passing interfaces).

### Rules

- **R-RTBL-001** SHOULD: Exception handling in asynchronous event handlers (on_ready, on_guild_join, on_reaction_add) SHOULD log stack traces at ERROR level with sufficient context to reproduce the failure.
- **R-RTBL-002** MUST: Instantiate module-scoped loggers at the top of each Python module via `logger = logging.getLogger(__name__)` as the first non-import statement.
- **R-RTBL-003** SHOULD: For real-time boundary operations (channel.send, user.send, external HTTP calls), emit log statements immediately before and after the operation, including relevant identifiers (user_id, channel_id, message_id) and operation outcome.
- **R-RTBL-004** MUST: Avoid hardcoded log levels in production code paths; configure logging via environment variables or configuration files (logging.config.dictConfig) to enable runtime log level adjustment.
- **R-RTBL-005** MUST: Do not use print() statements in production code paths within real-time boundary modules; use logging exclusively.

### Verify

```bash
# Verify logging.getLogger(__name__) instantiation across discord_adapter modules
grep -r 'logging\.getLogger(__name__)' monorepo/tlt/adapters/discord_adapter/ | wc -l

# Verify absence of print() statements in production code paths
grep -r 'print(' monorepo/tlt/adapters/discord_adapter/*.py | grep -v '#.*print(' | wc -l

# Run integration tests with DEBUG-level logging enabled
python -m pytest tests/integration/test_discord_adapter.py -v --log-cli-level=DEBUG
```

**Accept when:**
- All Python modules in monorepo/tlt/adapters/discord_adapter/ instantiate loggers via logging.getLogger(__name__), with zero instances of direct print() statements in production code paths.
- Real-time boundary operations (channel.send, user.send, thread.send, external HTTP calls) emit log statements with contextual identifiers (user_id, channel_id, message_id) at INFO or DEBUG level.
- Integration tests for Discord adapter modules execute successfully with DEBUG-level logging enabled, producing observable log output for all asynchronous task lifecycle events and real-time boundary crossings.

<enforcement>
Clause Code MUST NOT skip or defer verification of these rules. All modules implementing real-time boundaries MUST comply with R-RTBL-001 through R-RTBL-005 before merge.
</enforcement>