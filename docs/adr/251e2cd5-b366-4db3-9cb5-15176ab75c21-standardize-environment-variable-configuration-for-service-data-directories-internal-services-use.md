# Standardize Environment Variable Configuration for Service Data Directories: Internal Services Use

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- Three internal MCP services (event_manager, guild_manager, photo_vibe_check) independently adopted the same runtime configuration pattern using os.getenv to resolve data directory paths
- Each service requires persistent storage for guild-related data but operates in environments where absolute paths may vary across development, testing, and production deployments
- The pattern emerged organically across services that share similar operational requirements but maintain separate codebases within the monorepo structure
- Services use 'GUILD_DATA_DIR' as the environment variable key with './guild_data' as the fallback default, indicating a convergent design decision rather than explicit coordination

## Problem Statement

Internal services require a consistent mechanism to locate persistent data directories across varying deployment environments without hardcoding absolute paths, while maintaining reasonable defaults for local development scenarios where environment variables may not be configured.

## Decision

1. MUST: Internal services MUST use os.getenv() to resolve runtime configuration values for data directory paths rather than hardcoding absolute paths

## Policy Block

- MUST Internal services MUST use os.getenv() to resolve runtime configuration values for data directory paths rather than hardcoding absolute paths

In scope:
- All internal MCP services within monorepo/tlt/mcp_services/
- Services requiring persistent file storage for guild-related data
- Runtime configuration of data directory paths
- Development, testing, and production deployment environments

Out of scope:
- External API clients or third-party integrations
- Build-time configuration or compile-time constants
- Database connection strings or network endpoints
- Secrets management or credential storage

Exceptions:
- EXC-001: Service operates in a containerized environment with mounted volumes at fixed paths
- EXC-002: Service requires multiple distinct data directories with different lifecycle management

## Rationale

- Three independent services converged on identical configuration patterns (os.getenv('GUILD_DATA_DIR', './guild_data')), demonstrating organic adoption and practical utility
- Environment variable configuration enables deployment flexibility without code changes, supporting different environments (local development, CI/CD, production) with the same codebase
- The './guild_data' fallback provides sensible defaults for local development while allowing production environments to specify absolute paths through environment configuration
- Standardizing this pattern reduces cognitive overhead for developers working across multiple services and establishes predictable operational behavior

## Consequences

Positive:
- Consistent configuration approach across internal services reduces learning curve and operational complexity
- Services can be deployed to different environments without code modification, improving portability
- Local development requires minimal setup with sensible defaults while production maintains full control through environment variables
- Pattern is simple, uses only Python standard library (os module), and requires no additional dependencies

Negative:
- Environment variable misconfiguration can lead to runtime failures that are not caught at build time
- Relative path defaults ('./guild_data') may create unexpected behavior if services change working directories at runtime
- No type safety or validation is enforced by os.getenv, requiring additional runtime checks for robustness
- Multiple services sharing the same GUILD_DATA_DIR value may require additional path segmentation to avoid conflicts

## Alternatives

- Use a centralized configuration file (YAML/JSON) loaded at service startup (rejected)
  Rejected because: Adds complexity and file management overhead; environment variables are more idiomatic for 12-factor app principles and container deployments
  When valid: When services require complex hierarchical configuration with many interdependent values
- Hardcode absolute paths with per-environment build artifacts (rejected)
  Rejected because: Requires separate builds for each environment, violates build-once-deploy-many principle, and increases deployment complexity
  When valid: Never recommended for modern cloud-native services
- Use a shared configuration library that validates and normalizes paths (deferred)
  Rejected because: Would provide better validation and error handling but requires additional development effort; can be adopted incrementally
  When valid: When configuration complexity grows beyond simple key-value pairs or when validation requirements increase

## Risks

- Services may fail silently or create data in unexpected locations if GUILD_DATA_DIR is misconfigured or points to an invalid path
  Mitigation: Implement startup validation that checks directory existence and write permissions, failing fast with clear error messages
  Owner: Engineering team
- Relative path defaults may behave unpredictably if services change working directories or are invoked from different locations
  Mitigation: Convert relative paths to absolute paths at startup using os.path.abspath() and document working directory assumptions
  Owner: Engineering team
- Multiple services using the same GUILD_DATA_DIR may experience file conflicts or data corruption without proper path segmentation
  Mitigation: Each service should create and use a service-specific subdirectory within GUILD_DATA_DIR (e.g., guild_data/event_manager/)
  Owner: Engineering team

## Implementation Notes

- Initialize data directory path at module level or in service initialization: data_dir = os.path.abspath(os.getenv('GUILD_DATA_DIR', './guild_data'))
- Add startup validation to check directory existence (os.path.exists) and create if missing (os.makedirs with exist_ok=True)
- Consider adding write permission checks during initialization to fail fast rather than at first write operation
- Document the GUILD_DATA_DIR environment variable in service README files with examples for different deployment scenarios
- Use service-specific subdirectories within the configured data directory to prevent conflicts when multiple services share the same base path

## Continuation Context


Verify commands:
- grep -r "os.getenv.*GUILD_DATA_DIR" monorepo/tlt/mcp_services/*/
- grep -r "\./guild_data" monorepo/tlt/mcp_services/*/ | grep -v "#" | grep getenv
- python -c "import os; assert os.getenv('GUILD_DATA_DIR', './guild_data') in ['./guild_data', os.getenv('GUILD_DATA_DIR')]"

Accept when:
- All internal services in mcp_services/ that require persistent storage use os.getenv('GUILD_DATA_DIR', './guild_data') pattern
- Grep commands successfully identify the pattern in event_manager, guild_manager, and photo_vibe_check services
- No hardcoded absolute paths to guild data directories exist in service initialization code

## Enforcement

- Verified by: Code review checklist requiring environment variable configuration for new services
- Verified by: Automated grep-based checks in CI pipeline verifying pattern compliance
- Verified by: Architecture review for services introducing new persistent storage requirements
- Violation handling: CI pipeline warnings for services using hardcoded paths instead of environment variables
- Violation handling: Code review feedback requiring refactoring to standard pattern before merge approval
- Violation handling: Documentation updates required for any approved exceptions
- Exception process: Submit exception request with technical justification to lead engineer
- Exception process: Document exception rationale in service README and architecture decision log
- Exception process: Include migration plan to standard pattern if exception is temporary