# Standardize Environment-Based Configuration with Filesystem Fallback for Service Data Directories: Services Validate That

These rules are ALWAYS ACTIVE for all MCP services in `monorepo/tlt/mcp_services/*/` that require persistent data storage and runtime configuration of data directory paths.

### Rules

- **R-CONFIG-001** MUST: Services with persistent filesystem storage use `os.getenv('GUILD_DATA_DIR', './guild_data')` pattern with exact variable name and fallback path for data directory resolution.
- **R-CONFIG-002** MUST: Resolved data directory path be converted to absolute path using `os.path.abspath()` immediately after retrieval to eliminate working directory ambiguity.
- **R-CONFIG-003** MUST: Service initialization code log the resolved absolute data directory path at INFO level before any API endpoint registration or data access operations.
- **R-CONFIG-004** MAY: Services MAY validate that the resolved data directory exists and is writable during initialization, failing fast with clear error messages if validation fails.
- **R-CONFIG-005** MUST: Deployment documentation specify GUILD_DATA_DIR environment variable configuration for Docker and Kubernetes with concrete examples.
- **R-CONFIG-006** MUST: Test suites override GUILD_DATA_DIR to isolated temporary directories (via `tempfile.mkdtemp()`) without relying on fallback path.

### Verify

```bash
# Verify standard pattern usage across all MCP services
grep -r "os.getenv.*GUILD_DATA_DIR.*guild_data" monorepo/tlt/mcp_services/*/

# Verify no non-standard patterns exist
grep -r "getenv.*GUILD_DATA_DIR" monorepo/tlt/mcp_services/*/ | grep -v "os.getenv('GUILD_DATA_DIR', './guild_data')" && echo 'Non-standard pattern found' || echo 'Pattern compliant'

# Verify fallback works in isolation
python -c "import os; os.environ.pop('GUILD_DATA_DIR', None); from monorepo.tlt.mcp_services.event_manager.tools import *; print('Fallback works')" 2>&1 | grep -q 'guild_data'

# Verify absolute path conversion in service initialization
grep -r "os.path.abspath" monorepo/tlt/mcp_services/*/

# Verify startup logging of resolved path
grep -r "logger.info.*Data directory resolved" monorepo/tlt/mcp_services/*/
```

**Accept when:**
- All MCP services with persistent storage use `os.getenv('GUILD_DATA_DIR', './guild_data')` pattern with exact variable name and fallback path
- Service initialization code converts resolved path to absolute path using `os.path.abspath()`
- Service initialization code logs the resolved absolute data directory path at INFO level before API registration
- Services implement initialization validation checking `os.path.exists(data_dir)` and `os.access(data_dir, os.W_OK)` with clear error messages
- Deployment documentation (Docker, Kubernetes) specifies GUILD_DATA_DIR configuration with examples
- Test suites override GUILD_DATA_DIR to isolated temporary directories with automatic cleanup
- CI pipeline verification confirms pattern compliance across all services

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All R-CONFIG rules marked MUST are mandatory for services in scope. Violations block merge and require documented exceptions approved by architecture review.
</enforcement>