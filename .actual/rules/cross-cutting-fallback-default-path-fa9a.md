# Standardize Environment-Based Configuration with Filesystem Fallback for Service Data Directories: Fallback Default Path

These rules are ALWAYS ACTIVE for all MCP services in `monorepo/tlt/mcp_services/*/` that require persistent data storage and runtime configuration of data directory paths.

### Rules

- **R-FALLBACK-001** MUST: The fallback default path MUST be `'./guild_data'` (relative to service working directory) to enable zero-configuration local development.
- **R-FALLBACK-002** MUST: Use `os.getenv('GUILD_DATA_DIR', './guild_data')` pattern with exact variable name and fallback path in service initialization code.
- **R-FALLBACK-003** MUST: Convert the resolved path to an absolute path using `os.path.abspath()` immediately after retrieval to eliminate working directory ambiguity.
- **R-FALLBACK-004** MUST: Add startup logging that emits the resolved absolute path at INFO level before any API endpoint registration or data access operations.
- **R-FALLBACK-005** MUST: Implement initialization validation that checks `os.path.exists(data_dir)` and `os.access(data_dir, os.W_OK)`, failing fast with clear error messages if validation fails.
- **R-FALLBACK-006** SHOULD: Document the `GUILD_DATA_DIR` environment variable in service README files with examples for local development, Docker, and Kubernetes deployments.
- **R-FALLBACK-007** SHOULD: For testing, use pytest fixtures or test framework setup to set `GUILD_DATA_DIR` to temporary directories (`tempfile.mkdtemp()`) with automatic cleanup.

### Verify

```bash
# Verify all MCP services use the standard pattern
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
- Services validate directory writability during initialization and fail fast with clear error messages

<enforcement>
Claude Code MUST NOT skip or defer verification. All grep-based verification commands MUST pass before accepting changes to service initialization code. Code review MUST check for data directory configuration compliance. CI pipeline MUST fail if new services use hardcoded paths or different environment variable names without documented exception.
</enforcement>