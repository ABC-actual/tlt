# Standardize Environment Variable Configuration for Service Data Directories: Internal Services Use

These rules are ALWAYS ACTIVE for all internal MCP services within monorepo/tlt/mcp_services/ that require persistent file storage for guild-related data.

### Rules

- **R-ENVCONF-001** MUST: Internal services MUST use os.getenv() to resolve runtime configuration values for data directory paths rather than hardcoding absolute paths.
- **R-ENVCONF-002** MUST: Initialize data directory path at module level or in service initialization using the pattern: `data_dir = os.path.abspath(os.getenv('GUILD_DATA_DIR', './guild_data'))`
- **R-ENVCONF-003** MUST: Add startup validation to check directory existence using os.path.exists() and create if missing using os.makedirs() with exist_ok=True.
- **R-ENVCONF-004** SHOULD: Implement write permission checks during initialization to fail fast rather than at first write operation.
- **R-ENVCONF-005** SHOULD: Use service-specific subdirectories within the configured data directory to prevent conflicts when multiple services share the same base path (e.g., guild_data/event_manager/).
- **R-ENVCONF-006** SHOULD: Document the GUILD_DATA_DIR environment variable in service README files with examples for different deployment scenarios.

### Verify

```bash
# Verify pattern usage across internal services
grep -r "os.getenv.*GUILD_DATA_DIR" monorepo/tlt/mcp_services/*/

# Verify no hardcoded relative paths without getenv
grep -r "\./guild_data" monorepo/tlt/mcp_services/*/ | grep -v "#" | grep -v getenv

# Verify pattern correctness
python -c "import os; assert os.getenv('GUILD_DATA_DIR', './guild_data') in ['./guild_data', os.getenv('GUILD_DATA_DIR')]"
```

**Accept when:**
- All internal services in mcp_services/ that require persistent storage use os.getenv('GUILD_DATA_DIR', './guild_data') pattern
- Grep commands successfully identify the pattern in event_manager, guild_manager, and photo_vibe_check services
- No hardcoded absolute paths to guild data directories exist in service initialization code
- Startup validation logic is present in service initialization
- Service-specific subdirectories are used to prevent path conflicts

<enforcement>
Clause Code MUST NOT skip or defer verification. All services matching the scope MUST comply with R-ENVCONF-001 and R-ENVCONF-002 before merge approval. Violations trigger CI pipeline warnings and code review feedback requiring refactoring to standard pattern.
</enforcement>