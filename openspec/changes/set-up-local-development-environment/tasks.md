## 1. Local Database Environment

- [ ] 1.1 Add PostgreSQL and Cassandra services to Docker Compose with pinned image tags, published ports, named data volumes, and readiness checks; verify the Compose configuration parses and both services become healthy when started.
- [ ] 1.2 Add the required PostgreSQL and Cassandra runtime dependencies and environment-backed application connection settings with local defaults; verify the application starts and connects to both local services, and that valid overrides are honored.

## 2. Continuous Integration Build

- [ ] 2.1 Add a GitHub Actions workflow for pushes and pull requests that configures Java 25 and Maven caching, then runs `mvn --batch-mode --no-transfer-progress -s "$HOME/.m2/settings-global-maven-repo.xml" clean verify`; verify the workflow YAML and Maven build configuration.
- [ ] 2.2 Provision the Maven settings file from the `MAVEN_SETTINGS_XML` GitHub Actions secret with restrictive file permissions, fail clearly before Maven runs when the secret is missing or empty, and avoid logging its contents; verify both the configured and missing-secret workflow paths without exposing the secret.
