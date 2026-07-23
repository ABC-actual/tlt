# Standardize Environment-Based Configuration with Filesystem Fallback for Service Data Directories: Environment Variable Guild

These rules are ALWAYS ACTIVE for all MCP services in `monorepo/tlt/mcp_services/*/` that require persistent data storage and runtime configuration of data directory paths.

### Rules

- **R-ENV-001** MUST: The environment variable for guild data directories MUST be named `GUILD_DATA_DIR` to maintain consistency across services.
- **R-ENV-002** MUST: Use the pattern `os.getenv('GUILD_DATA_DIR', './guild_data')` in service initialization code before any API endpoint registration or data access operations.
- **R-ENV-003** MUST: Convert the resolved path to an absolute path using `os.path.abspath()` immediately after retrieval to eliminate working directory ambiguity.
- **R-ENV-004** MUST: Add startup logging that emits the resolved absolute path at INFO level: `logger.info(f'Data directory resolved to: {data_dir}')`.
- **R-ENV-005** MUST: Implement initialization validation that checks `os.path.exists(data_dir)` and `os.access(data_dir, os.W_OK)`, failing fast with clear error messages if validation fails.
- **R-ENV-006** SHOULD: Document the `GUILD_DATA_DIR` environment variable in service README files with examples for local development, Docker, and Kubernetes deployments.
- **R-ENV-007** SHOULD: For testing, use pytest fixtures or test framework setup to set `GUILD_DATA_DIR` to temporary directories (`tempfile.mkdtemp()`) with automatic cleanup.

### Verify

```bash
# Verify standard pattern is used across all services
grep -r "os.getenv.*GUILD_DATA_DIR.*guild_data" monorepo/tlt/mcp_services/*/

# Check for non-standard patterns
grep -r "getenv.*GUILD_DATA_DIR" monorepo/tlt/mcp_services/*/ | grep -v "os.getenv('GUILD_DATA_DIR', './guild_data')" && echo 'Non-standard pattern found' || echo 'Pattern compliant'

# Verify fallback works in isolation
python -c "import os; os.environ.pop('GUILD_DATA_DIR', None); from monorepo.tlt.mcp_services.event_manager.tools import *; print('Fallback works')" 2>&1 | grep -q 'guild_data'
```

**Accept when:**
- All MCP services with persistent storage use `os.getenv('GUILD_DATA_DIR', './guild_data')` pattern with exact variable name and fallback path
- Service initialization code logs the resolved absolute data directory path before API registration
- Deployment documentation specifies `GUILD_DATA_DIR` configuration for Docker and Kubernetes with examples
- Test suites override `GUILD_DATA_DIR` to isolated temporary directories without relying on fallback path
- Services validate directory existence and writability at startup, failing fast with clear error messages

<enforcement>
Claude Code MUST NOT skip or defer verification. All services matching the scope MUST comply with R-ENV-001 through R-ENV-005 (MUST rules). Violations block merge and trigger CI pipeline failure.
</enforcement>