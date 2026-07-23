# Adopt logging.getLogger(__name__) for Real-Time Boundary Logging: Log Messages Real

These rules are ALWAYS ACTIVE for all Python modules implementing real-time communication boundaries (Discord bot interactions, WebSocket handlers, streaming APIs, or similar asynchronous message-passing interfaces).

### Rules

- **R-LOG-001** SHOULD: Log messages at real-time boundaries SHOULD include contextual identifiers (user_id, channel_id, message_id, reminder_id, event_id) to enable correlation across distributed traces.
- **R-LOG-002** MUST: Instantiate module-scoped loggers at the top of each Python module using `logger = logging.getLogger(__name__)` as the first non-import statement.
- **R-LOG-003** MUST: Emit log statements immediately before and after real-time boundary operations (channel.send, user.send, thread.send, external HTTP calls), including relevant identifiers and operation outcome.
- **R-LOG-004** MUST: Wrap asynchronous event handlers (on_ready, on_guild_join, on_reaction_add) in try-except blocks that log exceptions at ERROR level with full stack traces and contextual state.
- **R-LOG-005** SHOULD: Configure logging via environment variables or configuration files (logging.config.dictConfig) to enable runtime log level adjustment without code changes.
- **R-LOG-006** MUST NOT: Use print() statements in production code paths; use logging.getLogger(__name__) instead.

### Verify

```bash
# Verify all modules instantiate loggers via logging.getLogger(__name__)
grep -r 'logging\.getLogger(__name__)' monorepo/tlt/adapters/discord_adapter/ | wc -l

# Verify no print() statements in production code paths
grep -r 'print(' monorepo/tlt/adapters/discord_adapter/*.py | grep -v '#.*print(' | wc -l

# Run integration tests with DEBUG-level logging
python -m pytest tests/integration/test_discord_adapter.py -v --log-cli-level=DEBUG
```

**Accept when:**
- All Python modules in monorepo/tlt/adapters/discord_adapter/ instantiate loggers via logging.getLogger(__name__), with zero instances of direct print() statements in production code paths.
- Real-time boundary operations (channel.send, user.send, thread.send, external HTTP calls) emit log statements with contextual identifiers (user_id, channel_id, message_id) at INFO or DEBUG level.
- Integration tests for Discord adapter modules execute successfully with DEBUG-level logging enabled, producing observable log output for all asynchronous task lifecycle events and real-time boundary crossings.

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All modules in scope MUST comply with R-LOG-001 through R-LOG-006 before code review approval.
</enforcement>