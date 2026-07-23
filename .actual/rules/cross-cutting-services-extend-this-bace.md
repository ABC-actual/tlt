# Standardize Environment Variable Configuration for Service Data Directories: Services Extend This

These rules are ALWAYS ACTIVE for all internal MCP services within monorepo/tlt/mcp_services/ that require persistent file storage for guild-related data or other runtime configuration across development, testing, and production deployment environments.

### Rules

- **R-ENVCONF-001** MUST: Use `os.getenv('GUILD_DATA_DIR', './guild_data')` pattern for resolving persistent data directory paths in service initialization.
- **R-ENVCONF-002** MUST: Convert relative path defaults to absolute paths at startup using `os.path.abspath(os.getenv('GUILD_DATA_DIR', './guild_data'))`.
- **R-ENVCONF-003** MUST: Implement startup validation that checks directory existence with `os.path.exists()` and creates missing directories with `os.makedirs(exist_ok=True)`.
- **R-ENVCONF-004** SHOULD: Add write permission checks during initialization to fail fast with clear error messages rather than at first write operation.
- **R-ENVCONF-005** SHOULD: Use service-specific subdirectories within the configured data directory (e.g., `guild_data/event_manager/`) to prevent conflicts when multiple services share the same base path.
- **R-ENVCONF-006** SHOULD: Document the `GUILD_DATA_DIR` environment variable in service README files with examples for different deployment scenarios (local development, CI/CD, production).
- **R-ENVCONF-007** MAY: Services MAY extend this pattern to additional configuration values beyond data directories using the same `os.getenv()` approach.

### Verify

```bash
# Verify pattern adoption across services
grep -r "os.getenv.*GUILD_DATA_DIR" monorepo/tlt/mcp_services/*/

# Verify relative path defaults are present
grep -r "\.\./guild_data" monorepo/tlt/mcp_services/*/ | grep -v "#" | grep getenv

# Verify no hardcoded absolute paths to guild data directories
grep -r "^[[:space:]]*guild_data[[:space:]]*=" monorepo/tlt/mcp_services/*/ | grep -v getenv | grep -v "#"

# Verify absolute path conversion at startup
grep -r "os.path.abspath" monorepo/tlt/mcp_services/*/

# Verify directory validation logic
grep -r "os.path.exists\|os.makedirs" monorepo/tlt/mcp_services/*/
```

**Accept when:**
- All internal services in mcp_services/ that require persistent storage use `os.getenv('GUILD_DATA_DIR', './guild_data')` pattern
- Grep commands successfully identify the pattern in event_manager, guild_manager, and photo_vibe_check services
- No hardcoded absolute paths to guild data directories exist in service initialization code
- Relative paths are converted to absolute paths using `os.path.abspath()` at startup
- Directory existence validation and creation logic is present in service initialization
- Service-specific subdirectories are used to prevent path conflicts
- Environment variable configuration is documented in service README files

<enforcement>
Claude Code MUST NOT skip or defer verification. All R-ENVCONF rules MUST be checked during code review and CI pipeline validation before merge approval. Violations result in CI pipeline warnings and code review feedback requiring refactoring to standard pattern.
</enforcement>