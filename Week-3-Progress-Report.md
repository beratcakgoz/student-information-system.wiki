## Week 3 - Application, Testing and Submission

**Period:** December 9–18, 2026

## Objectives

- Complete C++ application development.
- Implement PostgreSQL integration and CRUD operations.
- Complete CLI input validation and error handling.
- Finalize Docker and Bash integration.
- Implement automated unit and integration tests.
- Configure GitHub Actions CI.
- Complete project documentation.
- Publish the final Docker image.
- Prepare the final release, presentation and submission.

## Completed Tasks

### Database Integration

- Implemented environment-based database configuration.
- Established PostgreSQL connectivity using libpqxx.
- Implemented automatic database schema initialization.
- Implemented parameterized SQL queries and database transactions.
- Added database error handling.

### Student Management

- Implemented student creation, listing, updating and deletion.
- Added partial student information updates.
- Implemented duplicate ID handling.
- Added student ID, text field and email validation.
- Implemented command-line argument parsing.
- Added timestamped INFO and ERROR logging.

### Docker and Bash

- Completed application and database container integration.
- Finalized startup, shutdown and status scripts.
- Implemented database reset with confirmation.
- Implemented Docker Hub publishing.
- Verified database persistence after container removal.
- Added a command-line wrapper for application usage.
- Verified Bash syntax and ShellCheck compliance.

### Automated Testing

Implemented 24 automated tests using CMake and CTest.

| Test Category | Passed | Failed |
| --- | ---: | ---: |
| Unit Tests | 14 | 0 |
| Integration Tests | 10 | 0 |
| Total | 24 | 0 |

Integration tests use isolated Docker resources to protect the application's database.

### Continuous Integration

Configured GitHub Actions to automatically perform:

- Bash syntax validation.
- ShellCheck analysis.
- Docker application compilation.
- Unit test execution.
- PostgreSQL integration test execution.

The CI workflow successfully completed on both pull request and develop push events.

[Successful CI Run](https://github.com/beratcakgoz/student-information-system/actions/runs/49100225430)

### Docker Hub

Published the completed application image with the following tags:

- beratcakgoz/sis-project-app:v1.0
- beratcakgoz/sis-project-app:latest

Verified anonymous image pulls, application startup without rebuilding, CRUD operations, database persistence and application logging.

[Docker Hub Repository](https://hub.docker.com/r/beratcakgoz/sis-project-app)

### Documentation

- Finalized README.md.
- Created INSTALL.md.
- Created MANUAL.md.
- Documented application usage, installation, testing and troubleshooting.
- Added references to official technical documentation.

## GitHub Activities

| Activity | Week 3 |
| --- | ---: |
| Meaningful Commits | 8 |
| Created Issues | 8 |
| Completed Issues | 7 |
| Merged Pull Requests | 7 |
| Code Reviews | 7 |
| Automated Tests | 24 |

## Completed Pull Requests

- [PR #25 - Database Connection and Student Schema](https://github.com/beratcakgoz/student-information-system/pull/25)
- [PR #26 - Student CRUD Operations](https://github.com/beratcakgoz/student-information-system/pull/26)
- [PR #27 - CLI, Validation and Logging](https://github.com/beratcakgoz/student-information-system/pull/27)
- [PR #28 - Docker and Bash Integration](https://github.com/beratcakgoz/student-information-system/pull/28)
- [PR #29 - Unit and Integration Tests](https://github.com/beratcakgoz/student-information-system/pull/29)
- [PR #30 - GitHub Actions CI](https://github.com/beratcakgoz/student-information-system/pull/30)
- [PR #31 - Documentation and Docker Hub](https://github.com/beratcakgoz/student-information-system/pull/31)

## Challenges and Solutions

A libpqxx runtime compatibility issue was encountered in the host environment. Application execution and automated testing were performed inside the Ubuntu 24.04 Docker image to provide a consistent environment.

Separate Docker resources were used during integration testing to prevent changes to the main application database.

## Remaining Tasks

- Merge the final develop branch into main.
- Create the GitHub v1.0 release.
- Complete the final project verification.
- Prepare presentation slides and demo script.
- Prepare and complete the Blackboard submission.

## Current Status

Application development, automated testing, continuous integration, documentation and Docker Hub publishing have been completed successfully.

The project is currently in the final release and submission preparation stage.