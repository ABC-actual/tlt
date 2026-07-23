# Standardize Environment Variable Configuration for Service Data Directories: New Internal Services

These rules are ALWAYS ACTIVE for all internal MCP services within `monorepo/tlt/mcp_services/` that require persistent file storage for guild-related data.

### Rules

- **R-GUILD-001** SHOULD: New internal services requiring persistent storage SHOULD adopt the same environment variable configuration pattern for consistency, using `os.getenv('GUILD_DATA_DIR', './guild_data')` for data directory path resolution.
- **R-GUILD-002** MUST: Initialize data directory path at module level or in service initialization using `data_dir = os.path.abspath(os.getenv('GUILD_DATA_DIR', './guild_data'))`.
- **R-GUILD-003** MUST: Add startup validation to check directory existence using `os.path.exists()` and create if missing using `os.makedirs()` with `exist_ok=True`.
- **R-GUILD-004** SHOULD: Consider adding write permission checks during initialization to fail fast rather than at first write operation.
- **R-GUILD-005** SHOULD: Document the `GUILD_DATA_DIR` environment variable in service README files with examples for different deployment scenarios (development, testing, production).
- **R-GUILD-006** SHOULD: Use service-specific subdirectories within the configured data directory to prevent conflicts when multiple services share the same base path (e.g., `guild_data/event_manager/`).
- **R-GUILD-007** MUST NOT: Hardcode absolute paths to guild data directories in service initialization code.

### Verify

```bash
# Verify pattern adoption across services
grep -r "os.getenv.*GUILD_DATA_DIR" monorepo/tlt/mcp_services/*/

# Verify fallback default is present
grep -r "\./guild_data" monorepo/tlt/mcp_services/*/ | grep -v "#" | grep getenv

# Verify no hardcoded absolute paths exist
grep -r "^[[:space:]]*data_dir[[:space:]]*=" monorepo/tlt/mcp_services/*/ | grep -v getenv | grep -v "#"

# Verify abspath conversion is used
grep -r "os.path.abspath" monorepo/tlt/mcp_services/*/
```

**Accept when:**
- All internal services in `mcp_services/` that require persistent storage use `os.getenv('GUILD_DATA_DIR', './guild_data')` pattern
- Grep commands successfully identify the pattern in event_manager, guild_manager, and photo_vibe_check services
- No hardcoded absolute paths to guild data directories exist in service initialization code
- Data directory paths are converted to absolute paths using `os.path.abspath()` at startup
- Startup validation checks directory existence and creates missing directories
- Service-specific subdirectories are used to prevent conflicts between services

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for new internal services requiring persistent storage. Code review and CI pipeline checks MUST enforce compliance before merge approval.
</enforcement>