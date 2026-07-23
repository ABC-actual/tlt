# Standardize Environment-Based Configuration with GUILD_DATA_DIR Pattern: Public Contracts Exposed

These rules are ALWAYS ACTIVE for all MCP services within monorepo/tlt/mcp_services/ that require persistent data storage and runtime configuration management, particularly those exposing public API contracts through register_tools functions.

### Rules

- **R-GUILD-001** SHOULD: Public API contracts exposed through register_tools functions SHOULD document the GUILD_DATA_DIR environment variable in their service documentation.
- **R-GUILD-002** MUST: All MCP services with persistent storage MUST use `os.getenv('GUILD_DATA_DIR', './guild_data')` pattern at service initialization.
- **R-GUILD-003** MUST: Services MUST log the resolved data directory path at startup using loguru logger with format: `logger.info(f'Using data directory: {data_dir}')` immediately after resolution.
- **R-GUILD-004** MUST: Services MUST implement startup validation that checks directory existence with `os.path.exists(data_dir)` and write permissions with `os.access(data_dir, os.W_OK)` before service operations begin.
- **R-GUILD-005** MUST: Services MUST fail fast with clear error messages if directory validation fails, exiting with non-zero status.
- **R-GUILD-006** SHOULD: Service documentation SHOULD include GUILD_DATA_DIR environment variable with default value, expected format (absolute or relative path), and deployment examples.
- **R-GUILD-007** MAY: Services MAY use multiple distinct data directories for different data types (e.g., separate directories for events, photos, metadata) as documented exception EXC-001.
- **R-GUILD-008** MAY: Testing scenarios MAY programmatically override data directory without environment variables as documented exception EXC-002.

### Verify

```bash
# Check for GUILD_DATA_DIR pattern usage across services
grep -r "os.getenv('GUILD_DATA_DIR'" monorepo/tlt/mcp_services/

# Check for default guild_data path references
grep -r "'./guild_data'" monorepo/tlt/mcp_services/ | grep -v test

# Verify pattern resolution
python -c "import os; print(os.getenv('GUILD_DATA_DIR', './guild_data'))"

# Check for startup logging of resolved path
grep -r "logger.info.*data directory" monorepo/tlt/mcp_services/

# Verify directory validation checks
grep -r "os.path.exists.*os.access" monorepo/tlt/mcp_services/
```

**Accept when:**
- All MCP services with persistent storage use `os.getenv('GUILD_DATA_DIR', './guild_data')` pattern
- Services log the resolved data directory path at startup using loguru logger
- Service documentation includes GUILD_DATA_DIR environment variable with default value and usage examples
- Startup validation checks directory accessibility and fails fast with clear error messages on misconfiguration
- CI pipeline runs verify commands and confirms pattern compliance
- Integration tests verify services respect GUILD_DATA_DIR when set in test environment

<enforcement>
Claude Code MUST NOT skip or defer verification. All new MCP services with persistent storage MUST follow this pattern. Code review MUST block merge if environment configuration doesn't follow documented pattern. CI pipeline MUST fail if services with file I/O don't use the GUILD_DATA_DIR pattern.
</enforcement>