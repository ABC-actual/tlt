# Standardize Environment-Based Configuration with GUILD_DATA_DIR Pattern: Default Fallback Value

These rules are ALWAYS ACTIVE for all MCP services within monorepo/tlt/mcp_services/ that require persistent data storage and runtime configuration management, including event management, guild management, and photo processing services that expose public API contracts through register_tools functions.

### Rules

- **R-GUILD-001** MUST: The default fallback value for GUILD_DATA_DIR MUST be './guild_data' to support local development without environment configuration.
- **R-GUILD-002** MUST: Use `os.getenv('GUILD_DATA_DIR', './guild_data')` pattern at service initialization for data directory resolution.
- **R-GUILD-003** MUST: Add startup logging immediately after resolution using loguru logger: `logger.info(f'Using data directory: {data_dir}')` to provide operational visibility.
- **R-GUILD-004** MUST: Implement directory validation at startup that checks `os.path.exists(data_dir)` and `os.access(data_dir, os.W_OK)` before service operations begin.
- **R-GUILD-005** MUST: Fail fast with clear error messages if directory validation fails; services must exit with non-zero status on misconfiguration.
- **R-GUILD-006** SHOULD: Document GUILD_DATA_DIR in service README with default value, expected format (absolute or relative path), and deployment examples.
- **R-GUILD-007** SHOULD: For new environment variables following this pattern, always provide sensible defaults and document them alongside the variable name.
- **R-GUILD-008** MAY: Use command-line arguments for data directory configuration to complement environment variables for interactive/CLI usage scenarios, provided environment variable pattern remains primary.

### Verify

```bash
# Verify pattern usage across services
grep -r "os.getenv('GUILD_DATA_DIR'" monorepo/tlt/mcp_services/

# Verify default value consistency
grep -r "'./guild_data'" monorepo/tlt/mcp_services/ | grep -v test

# Test pattern resolution
python -c "import os; print(os.getenv('GUILD_DATA_DIR', './guild_data'))"

# Verify startup logging is present
grep -r "logger.info.*data directory" monorepo/tlt/mcp_services/

# Verify directory validation checks
grep -r "os.path.exists.*os.access" monorepo/tlt/mcp_services/
```

**Accept when:**
- All MCP services with persistent storage use `os.getenv('GUILD_DATA_DIR', './guild_data')` pattern
- Services log the resolved data directory path at startup using loguru logger
- Service documentation includes GUILD_DATA_DIR environment variable with default value and usage examples
- Startup validation checks directory accessibility and fails fast with clear error messages on misconfiguration
- Integration tests verify services respect GUILD_DATA_DIR when set in test environment
- CI pipeline runs verification commands and confirms pattern compliance across all in-scope services

<enforcement>
Clause Code MUST NOT skip or defer verification of these rules. Violations must be caught during code review and CI pipeline execution. New MCP services with persistent storage must comply before merge. Existing violations are tracked as technical debt with migration plan.
</enforcement>