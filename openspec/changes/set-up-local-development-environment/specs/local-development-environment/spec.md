## Purpose

Provides developers with a reproducible local PostgreSQL and Cassandra environment and application connectivity for developing the delivery tracker.

## ADDED Requirements

### Requirement: Local database services are available
The project SHALL provide a local environment that can start PostgreSQL and Cassandra together.

#### Scenario: Developer starts the local environment
- **WHEN** a developer starts the project’s local container environment
- **THEN** PostgreSQL and Cassandra services become available for the application

### Requirement: Application connects to both local databases
The application SHALL support configurable connections to PostgreSQL and Cassandra and provide local defaults compatible with the project’s local database environment.

#### Scenario: Application connects using local defaults
- **WHEN** the application starts with the local database services available and no connection overrides supplied
- **THEN** it connects to both PostgreSQL and Cassandra using the local defaults

#### Scenario: Application connects using overridden settings
- **WHEN** valid connection overrides for PostgreSQL and Cassandra are supplied
- **THEN** the application uses the supplied settings to connect to both databases
