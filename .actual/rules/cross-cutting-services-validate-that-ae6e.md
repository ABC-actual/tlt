# Standardize Environment Variable Configuration for Service Data Directories: Services Validate That

These rules are ALWAYS ACTIVE for all internal MCP services within monorepo/tlt/mcp_services/ that require persistent file storage for guild-related data.

### Rules

- **R-GUILD-001** SHOULD: Services SHOULD validate that the resolved data directory path exists and is writable during initialization.
- **R-GUILD-002** MUST: Services MUST use os.getenv('GUILD_DATA_DIR', './guild_data') pattern for data directory configuration.
- **R-GUILD-003** MUST: Services MUST convert relative paths to absolute paths at startup using os.path.abspath().
- **R-GUILD-004** SHOULD: Services SHOULD create and use service-specific subdirectories within GUILD_DATA_DIR (e.g., guild_data/service_name/) to prevent conflicts.
- **R-GUILD-005** SHOULD: Services SHOULD fail fast with clear error messages if directory validation fails during initialization.

### Verify

```bash
# Verify pattern compliance across services
grep -r "os.getenv.*GUILD_DATA_DIR" monorepo/tlt/mcp_services/*/

# Verify relative path defaults are present
grep -r "\.guild_data" monorepo/tlt/mcp_services/*/ | grep -v "#" | grep getenv

# Verify no hardcoded absolute paths to guild data directories
grep -r "^[[:space:]]*['\"]/(.*guild_data|/var|/home|/opt)" monorepo/tlt/mcp_services/*/

# Verify os.path.abspath usage in initialization
grep -r "os.path.abspath.*GUILD_DATA_DIR" monorepo/tlt/mcp_services/*/

# Verify directory existence checks
grep -r "os.path.exists.*data.*dir\|os.makedirs" monorepo/tlt/mcp_services/*/
```

**Accept when:**
- All internal services in mcp_services/ that require persistent storage use os.getenv('GUILD_DATA_DIR', './guild_data') pattern
- Grep commands successfully identify the pattern in event_manager, guild_manager, and photo_vibe_check services
- No hardcoded absolute paths to guild data directories exist in service initialization code
- Services convert relative paths to absolute paths using os.path.abspath() at startup
- Services implement directory existence and write permission validation during initialization
- Service-specific subdirectories are created within the configured data directory

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for services in scope. Code review and CI pipeline checks MUST enforce compliance before merge approval.
</enforcement>