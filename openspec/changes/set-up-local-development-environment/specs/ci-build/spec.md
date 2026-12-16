## Purpose

Automatically verifies proposed and committed changes by building the delivery-tracker project in GitHub Actions with the project’s required Maven configuration.

## ADDED Requirements

### Requirement: GitHub Actions builds the project
The project SHALL run a Maven verification build in GitHub Actions for pushes and pull requests.

#### Scenario: Build runs for a push or pull request
- **WHEN** a push or pull request triggers the workflow
- **THEN** the workflow runs the project’s Maven verification build using Java 25

### Requirement: CI uses the required Maven settings securely
The CI build SHALL use the Maven settings supplied through a GitHub Actions secret and SHALL NOT silently fall back to default Maven settings when the required settings are unavailable.

#### Scenario: Required Maven settings are available
- **WHEN** the workflow runs and the Maven settings secret is configured
- **THEN** Maven uses those settings for the verification build without exposing the secret contents in the job logs

#### Scenario: Required Maven settings are unavailable
- **WHEN** the workflow runs and the Maven settings secret is missing or empty
- **THEN** the workflow fails with a clear configuration error before starting the Maven build
