# Standardize Environment-Based Configuration with GUILD_DATA_DIR Pattern: Services Requiring Persistent

These rules are ALWAYS ACTIVE for all MCP services within the monorepo/tlt/mcp_services directory that require persistent data storage and runtime configuration management.

### Rules

- **R-GUILD-001** MUST: Services requiring persistent data storage MUST read the GUILD_DATA_DIR environment variable using `os.getenv('GUILD_DATA_DIR', './guild_data')` to determine the base data directory path.
- **R-GUILD-002** MUST: Services MUST log the resolved data directory path at startup using loguru logger with format: `logger.info(f'Using data directory: {data_dir}')`.
- **R-GUILD-003** MUST: Services MUST implement startup validation that checks directory existence with `os.path.exists(data_dir)` and write permissions with `os.access(data_dir, os.W_OK)` before service operations begin.
- **R-GUILD-004** MUST: Services MUST fail fast with clear error messages if directory validation fails, exiting with non-zero status.
- **R-GUILD-005** SHOULD: Service documentation (README) SHOULD include GUILD_DATA_DIR environment variable with default value, expected format (absolute or relative path), and deployment examples.
- **R-GUILD-006** MAY: Services MAY use command-line arguments as an override mechanism that complements the environment variable pattern for CLI interfaces.

### Verify

```bash
# Check for GUILD_DATA_DIR pattern usage
grep -r "os.getenv('GUILD_DATA_DIR'" monorepo/tlt/mcp_services/

# Check for default guild_data path references
grep -r "'./guild_data'" monorepo/tlt/mcp_services/ | grep -v test

# Verify pattern resolution
python -c "import os; print(os.getenv('GUILD_DATA_DIR', './guild_data'))"

# Check for startup logging of resolved path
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
- CI pipeline runs verify commands and confirms pattern compliance across all in-scope services
- Integration tests verify services respect GUILD_DATA_DIR when set in test environment

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All MCP services with persistent storage requirements MUST comply with R-GUILD-001 through R-GUILD-004 (MUST-level rules). Code review MUST block merge if environment configuration doesn't follow the documented pattern. CI pipeline MUST fail if new services with persistent storage don't use the GUILD_DATA_DIR pattern.
</enforcement>