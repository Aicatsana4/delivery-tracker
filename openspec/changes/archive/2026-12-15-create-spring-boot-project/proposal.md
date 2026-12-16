## Why

The delivery tracker needs a runnable application foundation before shipment APIs, persistence, and tracking workflows can be developed. Establishing the standard stack and a health endpoint provides a verifiable starting point for those follow-on features.

## What Changes

- Create a Spring Boot application using Java 25 and Maven.
- Add basic application configuration and expose the standard Spring Boot Actuator health endpoint.
- Add a `.gitignore` appropriate for the Java/Maven project.
- Verify that the project builds and the application starts.

## Capabilities

### New Capabilities
- `application-foundation`: Provides a runnable Spring Boot application and an Actuator health endpoint.

### Modified Capabilities

## Impact

- Adds the initial Java/Maven project structure, Spring Boot and Actuator dependencies, and application configuration.
- Adds the root `.gitignore`; no existing APIs or persisted data are affected.
