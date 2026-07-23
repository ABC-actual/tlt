# Standardize Environment-Based Configuration with GUILD_DATA_DIR Pattern: Services Requiring Persistent

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Activation

This ADR is ACTIVE for all MCP services within the monorepo/tlt/mcp_services directory that require persistent data storage and runtime configuration management.

## Context

- Three MCP services (event_manager, guild_manager, photo_vibe_check) independently adopted the same environment-based configuration pattern using os.getenv('GUILD_DATA_DIR', './guild_data') for data directory resolution
- Services require runtime-configurable storage paths to support multiple deployment environments (development, testing, production) without code changes
- The pattern emerged organically across services that share similar architectural concerns: persistent data storage, event management, and guild-scoped operations
- All three services use loguru for logging and expose public API contracts through register_tools functions, indicating a common service architecture pattern
- The configuration approach enables external clients to control data persistence locations through environment variables while providing sensible local defaults

## Problem Statement

MCP services within the monorepo require a consistent, environment-aware mechanism for configuring runtime data storage paths that supports multiple deployment contexts, enables testing isolation, and avoids hardcoded filesystem dependencies while maintaining backward compatibility with local development workflows.

## Decision

1. MUST: Services requiring persistent data storage MUST read the GUILD_DATA_DIR environment variable using os.getenv('GUILD_DATA_DIR', './guild_data') to determine the base data directory path

## Policy Block

- MUST Services requiring persistent data storage MUST read the GUILD_DATA_DIR environment variable using os.getenv('GUILD_DATA_DIR', './guild_data') to determine the base data directory path

In scope:
- All MCP services under monorepo/tlt/mcp_services/ that persist data to the filesystem
- Services exposing public API contracts through register_tools functions
- Event management, guild management, and photo processing services
- Runtime configuration affecting data storage, logging, and external client boundaries

Out of scope:
- In-memory only services with no persistent storage requirements
- Build-time or compile-time configuration
- Database connection strings or credentials (use separate secure configuration)
- Third-party library configuration not related to data directory paths

Exceptions:
- EXC-001: A service requires multiple distinct data directories for different data types (e.g., separate directories for events, photos, metadata)
- EXC-002: Testing scenarios require programmatic override of data directory without environment variables

## Rationale

- The pattern appears consistently across 3 independent services with 91.43% confidence, indicating organic convergence on a proven solution rather than arbitrary choice
- Environment-based configuration decouples deployment concerns from code, enabling the same service binary to operate in development, testing, and production contexts
- The './guild_data' default provides immediate usability for local development while the environment variable enables production deployments to specify appropriate persistent storage locations
- Using os.getenv with defaults follows Python ecosystem conventions and integrates naturally with container orchestration platforms (Docker, Kubernetes) that inject configuration through environment variables

## Consequences

Positive:
- Services can be deployed to different environments without code changes or recompilation
- Testing isolation improves as each test run can specify a unique temporary data directory via environment variable
- Local development experience remains simple with sensible defaults requiring no configuration
- Pattern aligns with twelve-factor app methodology for configuration management
- Operational visibility increases when services log their resolved configuration at startup

Negative:
- Environment variable proliferation can occur if pattern is extended without discipline, making deployment configuration complex
- Services become dependent on external environment configuration in production, requiring deployment documentation and runbooks
- Debugging configuration issues requires checking multiple sources (environment, defaults, runtime resolution)
- Path validation and error handling must be implemented by each service, as the pattern only addresses configuration sourcing

## Alternatives

- Use configuration files (YAML/JSON) for all runtime configuration including data directory paths (rejected)
  Rejected because: Configuration files add deployment complexity (file distribution, versioning, parsing dependencies) and don't integrate as naturally with container orchestration platforms that prefer environment-based configuration
  When valid: Valid for services with complex hierarchical configuration that exceeds what environment variables can reasonably express
- Hardcode data directory paths with compile-time or deployment-time substitution (rejected)
  Rejected because: Requires separate builds or deployment artifacts for each environment, prevents dynamic reconfiguration, and complicates testing workflows that need isolated data directories
  When valid: Valid only for single-environment deployments with no testing isolation requirements
- Use command-line arguments for data directory configuration (deferred)
  Rejected because: Not rejected but deferred; could complement environment variables for interactive/CLI usage scenarios
  When valid: Valid for services with CLI interfaces where users expect explicit argument control; can coexist with environment variable pattern as override mechanism

## Risks

- Services may fail silently or create data in unexpected locations if GUILD_DATA_DIR points to invalid or inaccessible paths
  Mitigation: Implement startup validation that checks directory existence, write permissions, and logs resolved paths; fail fast with clear error messages if validation fails
  Owner: Engineering team (service maintainers)
- Inconsistent environment variable naming across services could fragment the pattern and reduce operational consistency
  Mitigation: Document GUILD_DATA_DIR as the standard variable name in architecture guidelines; code review checklist includes verification of environment variable naming
  Owner: Architecture review team
- Default './guild_data' path may cause data collision or permission issues in shared development environments or containerized deployments
  Mitigation: Document that production deployments MUST set GUILD_DATA_DIR explicitly; container images should not rely on defaults; CI/CD pipelines enforce environment variable presence checks
  Owner: DevOps and platform engineering team

## Implementation Notes

- Import os module and use: data_dir = os.getenv('GUILD_DATA_DIR', './guild_data') at service initialization
- Add startup logging: logger.info(f'Using data directory: {data_dir}') immediately after resolution
- Implement directory validation: check os.path.exists(data_dir) and os.access(data_dir, os.W_OK) before service operations
- Document GUILD_DATA_DIR in service README with default value, expected format (absolute or relative path), and deployment examples
- For new environment variables following this pattern, always provide sensible defaults and document them alongside the variable name

## Continuation Context


Verify commands:
- grep -r "os.getenv('GUILD_DATA_DIR'" monorepo/tlt/mcp_services/
- grep -r "'./guild_data'" monorepo/tlt/mcp_services/ | grep -v test
- python -c "import os; print(os.getenv('GUILD_DATA_DIR', './guild_data'))"

Accept when:
- All MCP services with persistent storage use os.getenv('GUILD_DATA_DIR', './guild_data') pattern
- Services log the resolved data directory path at startup using loguru logger
- Service documentation includes GUILD_DATA_DIR environment variable with default value and usage examples
- Startup validation checks directory accessibility and fails fast with clear error messages on misconfiguration

## Enforcement

- Verified by: Automated code review checks grep for os.getenv('GUILD_DATA_DIR') pattern in services with file I/O
- Verified by: CI pipeline runs verify_commands and checks for pattern compliance
- Verified by: Architecture review for new MCP services validates environment configuration approach
- Verified by: Integration tests verify services respect GUILD_DATA_DIR when set in test environment
- Violation handling: CI pipeline fails if new services with persistent storage don't use the GUILD_DATA_DIR pattern
- Violation handling: Code review blocks merge if environment configuration doesn't follow documented pattern
- Violation handling: Existing violations are tracked as technical debt items with migration plan
- Violation handling: Services failing startup validation due to misconfigured paths log errors and exit with non-zero status
- Exception process: Submit exception request to architecture review team with justification for alternative approach
- Exception process: Document the alternative configuration mechanism in service README and architecture decision log
- Exception process: Exception approval requires demonstration that the standard pattern is insufficient for specific service requirements
- Exception process: Approved exceptions are reviewed annually to determine if they can converge back to standard pattern