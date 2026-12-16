## 1. Project Setup

- [x] 1.1 Add the Maven project structure and Spring Boot build configuration targeting Java 25, including the web and Actuator dependencies; verify `mvn clean package` succeeds with a Java 25 runtime.
- [x] 1.2 Add the application entry point, basic runtime configuration, and root `.gitignore`; verify the packaged application starts successfully.

## 2. Health Verification

- [x] 2.1 Launch the application and request `GET /actuator/health`; verify HTTP 200 and an overall `UP` status.
