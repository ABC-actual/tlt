# Standardize Environment-Based Configuration with Filesystem Fallback for Service Data Directories: Services Log Resolved

These rules are ALWAYS ACTIVE for all MCP services in `monorepo/tlt/mcp_services/*/` that require persistent data storage and runtime configuration of data directory paths.

### Rules

- **R-CONFIG-001** SHOULD: Services SHOULD log the resolved data directory path at startup for operational visibility.
- **R-CONFIG-002** MUST: Services MUST use `os.getenv('GUILD_DATA_DIR', './guild_data')` pattern with exact variable name and fallback path for data directory resolution.
- **R-CONFIG-003** MUST: Service initialization code MUST convert the resolved path to an absolute path using `os.path.abspath()` immediately after retrieval to eliminate working directory ambiguity.
- **R-CONFIG-004** MUST: Services MUST implement initialization validation that checks `os.path.exists(data_dir)` and `os.access(data_dir, os.W_OK)`, failing fast with clear error messages if validation fails.
- **R-CONFIG-005** SHOULD: Services SHOULD emit startup logging at INFO level with the resolved absolute path: `logger.info(f'Data directory resolved to: {data_dir}')`.
- **R-CONFIG-006** MUST: The `os.getenv('GUILD_DATA_DIR', './guild_data')` call MUST be placed in service initialization code before any API endpoint registration or data access operations.
- **R-CONFIG-007** SHOULD: Service README files SHOULD document the GUILD_DATA_DIR environment variable with examples for local development, Docker, and Kubernetes deployments.
- **R-CONFIG-008** SHOULD: Test suites SHOULD override GUILD_DATA_DIR to isolated temporary directories using `tempfile.mkdtemp()` with automatic cleanup, without relying on fallback path.

### Verify

```bash
# Verify standard pattern is used across all MCP services
grep -r "os.getenv.*GUILD_DATA_DIR.*guild_data" monorepo/tlt/mcp_services/*/

# Verify no non-standard patterns exist
grep -r "getenv.*GUILD_DATA_DIR" monorepo/tlt/mcp_services/*/ | grep -v "os.getenv('GUILD_DATA_DIR', './guild_data')" && echo 'Non-standard pattern found' || echo 'Pattern compliant'

# Verify fallback works in service initialization
python -c "import os; os.environ.pop('GUILD_DATA_DIR', None); from monorepo.tlt.mcp_services.event_manager.tools import *; print('Fallback works')" 2>&1 | grep -q 'guild_data'

# Verify startup logging is present
grep -r "logger.info.*Data directory resolved" monorepo/tlt/mcp_services/*/

# Verify os.path.abspath() is used
grep -r "os.path.abspath" monorepo/tlt/mcp_services/*/

# Verify initialization validation is present
grep -r "os.path.exists.*os.access" monorepo/tlt/mcp_services/*/
```

**Accept when:**
- All MCP services with persistent storage use `os.getenv('GUILD_DATA_DIR', './guild_data')` pattern with exact variable name and fallback path
- Service initialization code logs the resolved absolute data directory path before API registration
- Resolved paths are converted to absolute paths using `os.path.abspath()` immediately after retrieval
- Initialization validation checks both path existence and write accessibility, failing fast with clear error messages
- Deployment documentation specifies GUILD_DATA_DIR configuration for Docker and Kubernetes with examples
- Test suites override GUILD_DATA_DIR to isolated temporary directories without relying on fallback path
- Services start successfully with and without GUILD_DATA_DIR environment variable set

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for MCP services with persistent storage. Violations must be caught in code review and CI pipeline checks before merge.
</enforcement>