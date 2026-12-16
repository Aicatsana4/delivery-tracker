## Context

See proposal.md for motivation. The repository currently has no application source or build configuration. The project must target Java 25 and use Maven.

## Goals / Non-Goals

**Goals:**
- Keep the initial runtime surface small and independently verifiable.
- Use Spring Boot conventions so later application features can extend the foundation.

**Non-Goals:**
- Shipment APIs, persistence, database connectivity, container orchestration, and CI.
- Exposing management endpoints other than health.

## Decisions

- Use a Spring Boot version that supports Java 25, with Maven and the Spring Boot Maven plugin. This keeps framework dependency management and application startup aligned; managing the Spring dependencies manually would add maintenance without benefit at this stage.
- Use the Spring Boot web starter and Actuator, expose only the health management endpoint, and leave the default health response available at `/actuator/health`. This provides the requested HTTP application and health signal without broadening the management surface.
- Keep runtime settings in the standard application configuration file and use a root `.gitignore` for Maven build output, IDE metadata, and local-only files. This follows common Java project conventions without introducing environment-specific configuration.
- Verify the packaged build and launch the application, then request the health endpoint and confirm its HTTP status and `UP` response.

## Risks / Trade-offs

- [A Java 25 runtime may not be installed in every development environment] → Document Java 25 as a project prerequisite and verify using a Java 25 runtime.
- [A future Boot release may change defaults] → Explicitly configure health endpoint exposure and select a Boot release documented to support Java 25.
