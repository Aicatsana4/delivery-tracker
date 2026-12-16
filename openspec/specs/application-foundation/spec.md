# Application Foundation Specification

## Purpose

Provides the runnable application foundation and operational health signal needed to build and verify the delivery tracker.

## Requirements

### Requirement: Application can start
The delivery tracker SHALL start as a standalone application and serve HTTP requests when its runtime prerequisites are available.

#### Scenario: Application starts successfully
- **WHEN** the application is launched with a supported Java runtime
- **THEN** it starts successfully and accepts HTTP requests on its configured port

### Requirement: Application health is observable
The delivery tracker SHALL expose its overall health at `GET /actuator/health`.

#### Scenario: Running application reports healthy
- **WHEN** a client requests `GET /actuator/health` while the application is running
- **THEN** the endpoint responds with HTTP 200 and reports the overall status as `UP`
