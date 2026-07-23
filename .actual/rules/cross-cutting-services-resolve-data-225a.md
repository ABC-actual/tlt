# Standardize Environment-Based Configuration with Filesystem Fallback for Service Data Directories: Services Resolve Data

These rules are ALWAYS ACTIVE for all MCP services in `monorepo/tlt/mcp_services/*/` that require persistent data storage and runtime configuration of data directory paths.

### Rules

- **R-SRVDATA-001** SHOULD: Services SHOULD resolve the data directory path during service initialization before registering public API endpoints.
- **R-SRVDATA-002** MUST: Services MUST use `os.getenv('GUILD_DATA_DIR', './guild_data')` pattern with exact variable name and fallback path for data directory resolution.
- **R-SRVDATA-003** MUST: Services MUST convert the resolved path to an absolute path using `os.path.abspath()` immediately after retrieval to eliminate working directory ambiguity.
- **R-SRVDATA-004** MUST: Services MUST emit startup logging at INFO level showing the resolved absolute data directory path before API registration.
- **R-SRVDATA-005** MUST: Services MUST implement initialization validation checking `os.path.exists(data_dir)` and `os.access(data_dir, os.W_OK)`, failing fast with clear error messages if validation fails.
- **R-SRVDATA-006** SHOULD: Services SHOULD document the GUILD_DATA_DIR environment variable in service README files with examples for local development, Docker, and Kubernetes deployments.
- **R-SRVDATA-007** SHOULD: Test suites SHOULD override GUILD_DATA_DIR to isolated temporary directories using `tempfile.mkdtemp()` with automatic cleanup.

### Verify

```bash
# Verify standard pattern is used across all services
grep -r "os.getenv.*GUILD_DATA_DIR.*guild_data" monorepo/tlt/mcp_services/*/

# Verify no non-standard patterns exist
grep -r "getenv.*GUILD_DATA_DIR" monorepo/tlt/mcp_services/*/ | grep -v "os.getenv('GUILD_DATA_DIR', './guild_data')" && echo 'Non-standard pattern found' || echo 'Pattern compliant'

# Verify fallback works in isolation
python -c "import os; os.environ.pop('GUILD_DATA_DIR', None); from monorepo.tlt.mcp_services.event_manager.tools import *; print('Fallback works')" 2>&1 | grep -q 'guild_data'
```

**Accept when:**
- All MCP services with persistent storage use `os.getenv('GUILD_DATA_DIR', './guild_data')` pattern with exact variable name and fallback path
- Service initialization code logs the resolved absolute data directory path before API registration
- Deployment documentation specifies GUILD_DATA_DIR configuration for Docker and Kubernetes with examples
- Test suites override GUILD_DATA_DIR to isolated temporary directories without relying on fallback path
- Services validate directory existence and writability at startup with clear error messages

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for MCP services with persistent storage. Violations must be caught in code review or CI pipeline before merge.
</enforcement>