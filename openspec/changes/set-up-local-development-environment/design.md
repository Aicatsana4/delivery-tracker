## Context

The project is a Spring Boot 4 Maven application targeting Java 25. It currently has no database dependencies or local database configuration, and the only GitHub Actions workflow installs OpenSpec for the Copilot coding agent rather than building the project. See `proposal.md` for motivation and the capability specs for required behavior.

## Goals / Non-Goals

**Goals:**
- Keep the databases independently runnable for local application development.
- Make connection endpoints and credentials configurable without embedding credentials in source control.
- Run the same Maven verification lifecycle in CI that developers use to verify the project.

**Non-Goals:**
- Add shipment tables, migrations, repositories, or business logic.
- Containerize the Spring Boot application.
- Run database-backed integration tests as part of this change.

## Decisions

- **Use Docker Compose for PostgreSQL and Cassandra.** Compose provides a single, reproducible way to start both services. Use explicit supported image tags and named volumes for local data persistence rather than floating `latest` tags or ephemeral containers. Publish the standard database ports for a host-running application; allow connection settings to be overridden for other network layouts.
- **Configure application connections through environment-backed Spring properties.** Use host-local defaults matching the published Compose ports, with credentials supplied by local environment configuration rather than committed secrets. Add only the runtime dependencies and connection configuration needed to establish both connections; persistence models and schema management remain out of scope.
- **Add a separate GitHub Actions build workflow.** Trigger it on pushes and pull requests, configure Java 25 with Maven dependency caching, and run Maven's `clean verify` lifecycle. Keep the existing Copilot setup workflow's purpose unchanged.
- **Provision Maven settings from a GitHub Actions secret.** Store the complete settings XML in a repository or organization secret named `MAVEN_SETTINGS_XML`. In the workflow, verify it is present, write it with restrictive file permissions to `$HOME/.m2/settings-global-maven-repo.xml`, and pass that path explicitly to Maven with `-s`. Do not log the secret or fall back to another settings file; a missing secret must stop the job before Maven runs.

## Risks / Trade-offs

- [Risk] Cassandra may take longer to become ready than PostgreSQL → Add service health checks and document that local startup can take time; configure the application to report connection failures rather than masking them.
- [Risk] Forked pull requests do not receive repository or organization secrets → Fail with the required clear configuration error rather than use unapproved Maven settings; trusted maintainers can validate the change in a context where the secret is available.
- [Risk] Updating Compose image versions later can introduce incompatible local data formats → Pin explicit compatible image tags and document the named-volume reset implications when versions change.

## Migration Plan

No existing application data or database schema needs migration. Developers start the database services with Docker Compose and provide local connection credentials through environment configuration. Repository maintainers add `MAVEN_SETTINGS_XML` as a GitHub Actions secret before relying on the new CI workflow. To roll back, remove the new workflow and Compose configuration; named volumes can be retained or removed separately by the developer.
