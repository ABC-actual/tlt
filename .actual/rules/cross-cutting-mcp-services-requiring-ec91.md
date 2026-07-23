# Standardize Environment-Based Configuration with Filesystem Fallback for Service Data Directories: Mcp Services Requiring

These rules are ALWAYS ACTIVE for all MCP services in `monorepo/tlt/mcp_services/*/` that require persistent data storage and runtime configuration of data directory paths.

### Rules

- **R-MCP-001** MUST: All MCP services requiring persistent data storage MUST resolve data directory paths using `os.getenv()` with an environment variable name and a filesystem fallback default.
- **R-MCP-002** MUST: Use the exact pattern `os.getenv('GUILD_DATA_DIR', './guild_data')` for data directory resolution in service initialization code.
- **R-MCP-003** MUST: Convert the resolved path to an absolute path using `os.path.abspath()` immediately after retrieval to eliminate working directory ambiguity.
- **R-MCP-004** MUST: Add startup logging that emits the resolved absolute path at INFO level before any API endpoint registration or data access operations.
- **R-MCP-005** MUST: Implement initialization validation that checks `os.path.exists(data_dir)` and `os.access(data_dir, os.W_OK)`, failing fast with clear error messages if validation fails.
- **R-MCP-006** SHOULD: Document the `GUILD_DATA_DIR` environment variable in service README files with examples for local development, Docker, and Kubernetes deployments.
- **R-MCP-007** SHOULD: For testing, use pytest fixtures or test framework setup to set `GUILD_DATA_DIR` to temporary directories with automatic cleanup.

### Verify

```bash
# Verify all MCP services use the standard pattern
grep -r "os.getenv.*GUILD_DATA_DIR.*guild_data" monorepo/tlt/mcp_services/*/

# Check for non-standard patterns
grep -r "getenv.*GUILD_DATA_DIR" monorepo/tlt/mcp_services/*/ | grep -v "os.getenv('GUILD_DATA_DIR', './guild_data')" && echo 'Non-standard pattern found' || echo 'Pattern compliant'

# Verify fallback works in isolation
python -c "import os; os.environ.pop('GUILD_DATA_DIR', None); from monorepo.tlt.mcp_services.event_manager.tools import *; print('Fallback works')" 2>&1 | grep -q 'guild_data'

# Verify absolute path conversion is present
grep -r "os.path.abspath" monorepo/tlt/mcp_services/*/

# Verify startup logging is present
grep -r "logger.info.*Data directory resolved" monorepo/tlt/mcp_services/*/
```

**Accept when:**
- All MCP services with persistent storage use `os.getenv('GUILD_DATA_DIR', './guild_data')` pattern with exact variable name and fallback path
- Service initialization code logs the resolved absolute data directory path before API registration
- Resolved paths are converted to absolute paths using `os.path.abspath()`
- Initialization validation checks both existence and write permissions with clear error messages
- Deployment documentation specifies `GUILD_DATA_DIR` configuration for Docker and Kubernetes with examples
- Test suites override `GUILD_DATA_DIR` to isolated temporary directories without relying on fallback path
- No services use hardcoded absolute paths or different environment variable names without documented exceptions

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for MCP services requiring persistent data storage. Violations must be caught during code review and CI pipeline checks before merge.
</enforcement>