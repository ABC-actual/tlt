# Standardize Environment Variable Configuration for Service Data Directories: Services Requiring Guild

These rules are ALWAYS ACTIVE for all internal MCP services within monorepo/tlt/mcp_services/ that require persistent file storage for guild-related data.

### Rules

- **R-GUILD-001** MUST: Services requiring guild data storage MUST read the 'GUILD_DATA_DIR' environment variable as the primary configuration source.
- **R-GUILD-002** MUST: Initialize data directory path using the pattern `data_dir = os.path.abspath(os.getenv('GUILD_DATA_DIR', './guild_data'))`.
- **R-GUILD-003** MUST: Add startup validation to check directory existence using `os.path.exists()` and create if missing using `os.makedirs()` with `exist_ok=True`.
- **R-GUILD-004** SHOULD: Implement write permission checks during initialization to fail fast rather than at first write operation.
- **R-GUILD-005** SHOULD: Use service-specific subdirectories within the configured data directory to prevent conflicts when multiple services share the same base path (e.g., guild_data/event_manager/).
- **R-GUILD-006** SHOULD: Document the GUILD_DATA_DIR environment variable in service README files with examples for different deployment scenarios.

### Verify

```bash
# Verify pattern usage across services
grep -r "os.getenv.*GUILD_DATA_DIR" monorepo/tlt/mcp_services/*/

# Verify relative path defaults
grep -r "\.\./guild_data" monorepo/tlt/mcp_services/*/ | grep -v "#" | grep getenv

# Verify pattern correctness
python -c "import os; assert os.getenv('GUILD_DATA_DIR', './guild_data') in ['./guild_data', os.getenv('GUILD_DATA_DIR')]"
```

**Accept when:**
- All internal services in mcp_services/ that require persistent storage use `os.getenv('GUILD_DATA_DIR', './guild_data')` pattern
- Grep commands successfully identify the pattern in event_manager, guild_manager, and photo_vibe_check services
- No hardcoded absolute paths to guild data directories exist in service initialization code
- Startup validation logic is present in service initialization
- Service-specific subdirectories are used to prevent path conflicts

<enforcement>
Claude Code MUST NOT skip or defer verification. All services matching the scope MUST comply with R-GUILD-001 through R-GUILD-006. Code review and CI pipeline checks are mandatory before merge approval.
</enforcement>