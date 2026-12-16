## Why

The project currently has no reproducible local database environment or automated project build on GitHub Actions. Adding both now gives development a consistent PostgreSQL/Cassandra setup and catches build failures on proposed changes.

## What Changes

- Add PostgreSQL and Cassandra services for local development through Docker Compose.
- Configure the Spring Boot application to connect to both databases using configurable settings with local Compose defaults.
- Add a GitHub Actions workflow that builds the Maven project with the configured Java version.

## Capabilities

### New Capabilities
- `local-development-environment`: Provides local PostgreSQL and Cassandra services and application connectivity to both.
- `ci-build`: Automatically builds the Maven project in GitHub Actions.

### Modified Capabilities

## Impact

- Adds Docker Compose configuration and application database connection configuration.
- Adds a GitHub Actions workflow for Maven builds.
- Affects local developer prerequisites and CI execution; does not change public HTTP API behavior.
