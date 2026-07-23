# Standardize Environment-Based Configuration with GUILD_DATA_DIR Pattern: Services Extend Pattern

These rules are ALWAYS ACTIVE for all MCP services within the monorepo/tlt/mcp_services directory that require persistent data storage and runtime configuration management.

### Rules

- **R-GUILD-001** MUST: Use `os.getenv('GUILD_DATA_DIR', './guild_data')` pattern for data directory resolution in services with persistent storage.
- **R-GUILD-002** MUST: Add startup logging that outputs the resolved data directory path using loguru logger immediately after resolution.
- **R-GUILD-003** MUST: Implement directory validation at service initialization that checks `os.path.exists(data_dir)` and `os.access(data_dir, os.W_OK)` before service operations begin.
- **R-GUILD-004** MUST: Fail fast with clear error messages if directory validation fails; services must exit with non-zero status on misconfiguration.
- **R-GUILD-005** MUST: Document GUILD_DATA_DIR in service README with default value, expected format (absolute or relative path), and deployment examples.
- **R-GUILD-006** MAY: Services MAY extend the pattern with additional environment variables for service-specific configuration needs following the same `os.getenv` pattern with sensible defaults.
- **R-GUILD-007** SHOULD: Follow Python ecosystem conventions and integrate naturally with container orchestration platforms (Docker, Kubernetes) that inject configuration through environment variables.

### Verify

```bash
# Verify GUILD_DATA_DIR pattern usage across services
grep -r "os.getenv('GUILD_DATA_DIR'" monorepo/tlt/mcp_services/

# Verify default path references
grep -r "'./guild_data'" monorepo/tlt/mcp_services/ | grep -v test

# Test pattern resolution
python -c "import os; print(os.getenv('GUILD_DATA_DIR', './guild_data'))"

# Verify startup logging for data directory
grep -r "logger.info.*data directory" monorepo/tlt/mcp_services/

# Verify directory validation checks
grep -r "os.path.exists" monorepo/tlt/mcp_services/ | grep -i guild
grep -r "os.access.*W_OK" monorepo/tlt/mcp_services/
```

**Accept when:**
- All MCP services with persistent storage use `os.getenv('GUILD_DATA_DIR', './guild_data')` pattern
- Services log the resolved data directory path at startup using loguru logger
- Service documentation includes GUILD_DATA_DIR environment variable with default value and usage examples
- Startup validation checks directory accessibility and fails fast with clear error messages on misconfiguration
- Integration tests verify services respect GUILD_DATA_DIR when set in test environment
- New services with persistent storage follow the documented pattern without exception

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All MCP services with file I/O must be checked for pattern compliance before merge. CI pipeline MUST fail if new services with persistent storage do not use the GUILD_DATA_DIR pattern. Code review MUST block merge if environment configuration does not follow this documented pattern.
</enforcement>