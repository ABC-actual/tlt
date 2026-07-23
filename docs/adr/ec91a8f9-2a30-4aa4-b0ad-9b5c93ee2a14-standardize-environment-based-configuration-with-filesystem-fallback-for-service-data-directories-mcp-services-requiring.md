# Standardize Environment-Based Configuration with Filesystem Fallback for Service Data Directories: Mcp Services Requiring

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Activation

This ADR is ACTIVE for all MCP services that require persistent data storage and runtime configuration of data directory paths.

## Context

- MCP services (event_manager, guild_manager, photo_vibe_check) require persistent storage for guild data, events, and photo metadata across service restarts and deployments
- Services operate in multiple runtime environments (development, testing, production) where filesystem paths may differ based on container orchestration, local development setups, or CI/CD pipelines
- The codebase uses os.getenv('GUILD_DATA_DIR', './guild_data') pattern consistently across three services to resolve data directory paths at runtime
- Services expose public API contracts (register_tools, create_event, get_guild_info, submit_photo_dm) that depend on reliable access to persistent storage configured at service initialization
- The pattern provides deployment flexibility while maintaining a sensible local development default without requiring environment configuration for basic functionality

## Problem Statement

MCP services need a consistent, environment-aware mechanism to locate persistent data directories that works across diverse deployment contexts (containers, local development, CI/CD) while maintaining simplicity for developers who should not need to configure paths for basic local testing.

## Decision

1. MUST: All MCP services requiring persistent data storage MUST resolve data directory paths using os.getenv() with an environment variable name and a filesystem fallback default

## Policy Block

- MUST All MCP services requiring persistent data storage MUST resolve data directory paths using os.getenv() with an environment variable name and a filesystem fallback default

In scope:
- All MCP services in monorepo/tlt/mcp_services/* that persist data to the filesystem
- Services exposing public API contracts that depend on persistent storage (event_manager, guild_manager, photo_vibe_check)
- Service initialization code that establishes runtime configuration before API registration
- Deployment configurations (Docker, Kubernetes, systemd) that need to override default data paths

Out of scope:
- Services that use exclusively in-memory storage without filesystem persistence
- Database connection strings or remote storage URLs (S3, blob storage) which require different configuration patterns
- Temporary directories for ephemeral processing (use system temp directories instead)
- Static asset paths bundled with service code at build time

Exceptions:
- EXC-001: A service requires multiple distinct data directories with different lifecycle or permission requirements
- EXC-002: Testing environments need to isolate data directories per test run to enable parallel test execution

## Rationale

- The pattern appears consistently across 3 services (event_manager, guild_manager, photo_vibe_check) with 91.43% confidence, indicating established practice rather than isolated implementation
- Environment-based configuration with filesystem fallback separates deployment concerns from code, enabling the same service binary to run in development (./guild_data) and production (mounted volumes) without code changes
- The './guild_data' fallback provides immediate functionality for developers cloning the repository without requiring environment setup, reducing onboarding friction
- Using os.getenv() at runtime rather than build-time configuration supports dynamic environments like container orchestration where paths are injected at deployment time

## Consequences

Positive:
- Services can be deployed to different environments (local, Docker, Kubernetes) without code modification, only environment variable configuration
- Developers can run services locally with zero configuration, improving development velocity and reducing setup documentation burden
- Data directory paths are visible in deployment manifests (docker-compose.yml, k8s ConfigMaps) rather than buried in code, improving operational transparency
- Testing frameworks can override GUILD_DATA_DIR to isolate test data, enabling parallel test execution and preventing test pollution

Negative:
- Relative path fallback './guild_data' creates implicit dependency on working directory, which may differ between execution contexts (systemd, cron, manual invocation)
- Services fail silently or with unclear errors if the resolved directory is not writable, requiring runtime validation logic
- Multiple services using the same GUILD_DATA_DIR value may conflict if deployed to the same host without path isolation
- Environment variable configuration is invisible in code, requiring developers to discover it through documentation or deployment manifests

## Alternatives

- Use absolute paths hardcoded in service code (e.g., /var/lib/guild_data) (rejected)
  Rejected because: Hardcoded absolute paths prevent local development without root privileges and require code changes for different deployment environments, violating twelve-factor app principles
  When valid: Only valid for single-deployment services that will never run in development or multiple production environments
- Use configuration files (YAML/JSON) to specify data directory paths (rejected)
  Rejected because: Configuration files add deployment complexity (file distribution, parsing, validation) and do not integrate naturally with container orchestration environment injection patterns
  When valid: Valid for services with complex multi-value configuration that exceeds environment variable ergonomics (dozens of settings)
- Use command-line arguments to specify data directory at service startup (deferred)
  Rejected because: Command-line arguments provide explicit visibility but require changes to all service invocation points (systemd units, Docker CMD, k8s args); could complement environment variables for override scenarios
  When valid: Valid as an additional override mechanism for operational troubleshooting or one-off service invocations

## Risks

- Relative path fallback './guild_data' may resolve to unexpected locations if service working directory is not controlled, leading to data loss or permission errors
  Mitigation: Services should log the absolute resolved path at startup and validate directory writability during initialization; deployment documentation must specify working directory requirements
  Owner: Service maintainers and platform engineering team
- Multiple services sharing the same GUILD_DATA_DIR on a single host may experience data corruption or locking conflicts
  Mitigation: Deployment configurations should use service-specific subdirectories or unique environment variable values per service; document data directory isolation requirements in deployment guide
  Owner: Platform engineering and deployment automation team
- Environment variable typos or missing configuration in production may silently fall back to './guild_data', causing data to be written to ephemeral container filesystems
  Mitigation: Implement startup validation that checks for production environment indicators and fails fast if GUILD_DATA_DIR is not explicitly set; add monitoring for data directory disk usage
  Owner: Service reliability engineering team

## Implementation Notes

- Place the os.getenv('GUILD_DATA_DIR', './guild_data') call in service initialization code before any API endpoint registration or data access operations
- Convert the resolved path to an absolute path using os.path.abspath() immediately after retrieval to eliminate working directory ambiguity
- Add startup logging that emits the resolved absolute path at INFO level: logger.info(f'Data directory resolved to: {data_dir}')
- Implement initialization validation that checks os.path.exists(data_dir) and os.access(data_dir, os.W_OK), failing fast with clear error messages if validation fails
- Document the GUILD_DATA_DIR environment variable in service README files with examples for local development, Docker, and Kubernetes deployments
- For testing, use pytest fixtures or test framework setup to set GUILD_DATA_DIR to temporary directories (tempfile.mkdtemp()) with automatic cleanup

## Continuation Context


Verify commands:
- grep -r "os.getenv.*GUILD_DATA_DIR.*guild_data" monorepo/tlt/mcp_services/*/
- grep -r "getenv.*GUILD_DATA_DIR" monorepo/tlt/mcp_services/*/ | grep -v "os.getenv('GUILD_DATA_DIR', './guild_data')" && echo 'Non-standard pattern found' || echo 'Pattern compliant'
- python -c "import os; os.environ.pop('GUILD_DATA_DIR', None); from monorepo.tlt.mcp_services.event_manager.tools import *; print('Fallback works')" 2>&1 | grep -q 'guild_data'

Accept when:
- All MCP services with persistent storage use os.getenv('GUILD_DATA_DIR', './guild_data') pattern with exact variable name and fallback path
- Service initialization code logs the resolved absolute data directory path before API registration
- Deployment documentation specifies GUILD_DATA_DIR configuration for Docker and Kubernetes with examples
- Test suites override GUILD_DATA_DIR to isolated temporary directories without relying on fallback path

## Enforcement

- Verified by: Automated grep-based verification in CI pipeline checking for os.getenv('GUILD_DATA_DIR', './guild_data') pattern in service initialization code
- Verified by: Code review checklist requiring data directory configuration review for new MCP services
- Verified by: Integration tests that verify services start successfully with and without GUILD_DATA_DIR environment variable set
- Violation handling: CI pipeline fails if new services use hardcoded paths or different environment variable names without documented exception
- Violation handling: Code review blocks merge if data directory configuration does not follow standard pattern or lacks initialization validation
- Violation handling: Runtime monitoring alerts if services write data outside configured data directories, indicating configuration drift
- Exception process: Service maintainer documents the specific requirement that necessitates deviation from standard pattern in service README
- Exception process: Architecture review approves exception with documented rationale and alternative approach
- Exception process: Exception is recorded in ADR updates or service-specific architecture documentation with approval date and reviewers