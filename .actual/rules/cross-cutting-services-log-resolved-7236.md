# Standardize Environment-Based Configuration with GUILD_DATA_DIR Pattern: Services Log Resolved

These rules are ALWAYS ACTIVE for all MCP services within monorepo/tlt/mcp_services/ that require persistent data storage and runtime configuration management.

### Rules

- **R-GUILD-001** SHOULD: Services SHOULD log the resolved data directory path at startup using loguru logger for operational visibility.

### Verify

```bash
# Check for GUILD_DATA_DIR pattern usage across services
grep -r "os.getenv('GUILD_DATA_DIR'" monorepo/tlt/mcp_services/

# Check for default guild_data path references
grep -r "'./guild_data'" monorepo/tlt/mcp_services/ | grep -v test

# Verify pattern resolution works
python -c "import os; print(os.getenv('GUILD_DATA_DIR', './guild_data'))"
```

**Accept when:**
- All MCP services with persistent storage use `os.getenv('GUILD_DATA_DIR', './guild_data')` pattern
- Services log the resolved data directory path at startup using loguru logger
- Service documentation includes GUILD_DATA_DIR environment variable with default value and usage examples
- Startup validation checks directory accessibility and fails fast with clear error messages on misconfiguration

<enforcement>
Claude Code MUST NOT skip or defer verification. All MCP services with file I/O must be checked for pattern compliance before acceptance.
</enforcement>