# Adopt logging.getLogger(__name__) for Real-Time Boundary Logging: Logging Statements Emitted

These rules are ALWAYS ACTIVE for all Python modules implementing real-time communication boundaries (Discord bot interactions, WebSocket handlers, streaming APIs, or similar asynchronous message-passing interfaces) within the monorepo.

### Rules

- **R-LOG-001** MUST: Logging statements MUST be emitted at real-time boundary crossings, including message send operations (channel.send, user.send, thread.send), external HTTP client calls, and asynchronous task lifecycle events (start, cancel, exception).
- **R-LOG-002** MUST: Instantiate module-scoped loggers at the top of each Python module using `logger = logging.getLogger(__name__)`. This must be the first non-import statement in the module.
- **R-LOG-003** MUST: For real-time boundary operations (channel.send, user.send, external HTTP calls), emit log statements immediately before and after the operation, including relevant identifiers (user_id, channel_id, message_id) and operation outcome (success, exception type).
- **R-LOG-004** MUST: For asynchronous event handlers (on_ready, on_guild_join, on_reaction_add), wrap handler bodies in try-except blocks that log exceptions at ERROR level with full stack traces and contextual state (guild_id, user_id, event type).
- **R-LOG-005** SHOULD: Configure logging via environment variables or configuration files (logging.config.dictConfig) to enable runtime log level adjustment without code changes. Avoid hardcoded log levels in production code paths.
- **R-LOG-006** SHOULD: Establish log level guidelines (INFO for lifecycle events, DEBUG for high-frequency operations) and implement asynchronous log handlers (QueueHandler) to decouple logging I/O from critical paths.

### Verify

```bash
# Count module-scoped logger instantiations in discord_adapter
grep -r 'logging\.getLogger(__name__)' monorepo/tlt/adapters/discord_adapter/ | wc -l

# Count print() statements in production code (excluding comments)
grep -r 'print(' monorepo/tlt/adapters/discord_adapter/*.py | grep -v '#.*print(' | wc -l

# Run integration tests with DEBUG-level logging enabled
python -m pytest tests/integration/test_discord_adapter.py -v --log-cli-level=DEBUG
```

**Accept when:**
- All Python modules in monorepo/tlt/adapters/discord_adapter/ instantiate loggers via `logging.getLogger(__name__)`, with zero instances of direct print() statements in production code paths.
- Real-time boundary operations (channel.send, user.send, thread.send, external HTTP calls) emit log statements with contextual identifiers (user_id, channel_id, message_id) at INFO or DEBUG level.
- Integration tests for Discord adapter modules execute successfully with DEBUG-level logging enabled, producing observable log output for all asynchronous task lifecycle events and real-time boundary crossings.

<enforcement>
Claude Code MUST NOT skip or defer verification. All three verify commands must pass before accepting changes to modules in scope.
</enforcement>