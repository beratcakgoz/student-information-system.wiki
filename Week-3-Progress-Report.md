<html>
<body>
<!--StartFragment--><h2><span>Week 3 - Application, Testing and Submission</span></h2><p><strong><span>Period:</span></strong><span> December 9–18, 2026</span></p><h2><span>Objectives</span></h2><ul><li><p><span>Complete C++ application development.</span></p></li><li><p><span>Implement PostgreSQL database integration and CRUD operations.</span></p></li><li><p><span>Complete CLI input validation and error handling.</span></p></li><li><p><span>Finalize Docker and Bash integration.</span></p></li><li><p><span>Implement automated unit and integration tests.</span></p></li><li><p><span>Configure GitHub Actions CI.</span></p></li><li><p><span>Complete project documentation.</span></p></li><li><p><span>Publish the final Docker image.</span></p></li><li><p><span>Prepare the final release, presentation and submission.</span></p></li></ul><h2><span>Completed Tasks</span></h2><h3><span>Database Integration</span></h3><ul><li><p><span>Implemented environment-based database configuration.</span></p></li><li><p><span>Established PostgreSQL connectivity using libpqxx.</span></p></li><li><p><span>Implemented automatic database schema initialization.</span></p></li><li><p><span>Implemented parameterized SQL queries and database transactions.</span></p></li><li><p><span>Added database error handling.</span></p></li></ul><h3><span>Student Management</span></h3><ul><li><p><span>Implemented student creation, listing, updating and deletion.</span></p></li><li><p><span>Added partial student information updates.</span></p></li><li><p><span>Implemented duplicate ID handling.</span></p></li><li><p><span>Added student ID, text field and email validation.</span></p></li><li><p><span>Implemented command-line argument parsing.</span></p></li><li><p><span>Added timestamped INFO and ERROR logging.</span></p></li></ul><h3><span>Docker and Bash</span></h3><ul><li><p><span>Completed application and database container integration.</span></p></li><li><p><span>Finalized startup, shutdown and status scripts.</span></p></li><li><p><span>Implemented database reset with confirmation.</span></p></li><li><p><span>Implemented Docker Hub publishing.</span></p></li><li><p><span>Verified database persistence after container removal.</span></p></li><li><p><span>Added a command-line wrapper for application usage.</span></p></li><li><p><span>Verified Bash syntax and ShellCheck compliance.</span></p></li></ul><h3><span>Automated Testing</span></h3><p><span>Implemented 24 automated tests using CMake and CTest.</span></p>
Test Category | Passed | Failed
-- | -- | --
Unit Tests | 14 | 0
Integration Tests | 10 | 0
Total | 24 | 0

<h2><span>Completed Pull Requests</span></h2><ul><li><p><a href="https://github.com/beratcakgoz/student-information-system/pull/25"><span>PR #25 - Database Connection and Student Schema</span></a></p></li><li><p><a href="https://github.com/beratcakgoz/student-information-system/pull/26"><span>PR #26 - Student CRUD Operations</span></a></p></li><li><p><a href="https://github.com/beratcakgoz/student-information-system/pull/27"><span>PR #27 - CLI, Validation and Logging</span></a></p></li><li><p><a href="https://github.com/beratcakgoz/student-information-system/pull/28"><span>PR #28 - Docker and Bash Integration</span></a></p></li><li><p><a href="https://github.com/beratcakgoz/student-information-system/pull/29"><span>PR #29 - Unit and Integration Tests</span></a></p></li><li><p><a href="https://github.com/beratcakgoz/student-information-system/pull/30"><span>PR #30 - GitHub Actions CI</span></a></p></li><li><p><a href="https://github.com/beratcakgoz/student-information-system/pull/31"><span>PR #31 - Documentation and Docker Hub</span></a></p></li></ul><h2><span>Challenges and Solutions</span></h2><p><span>A libpqxx runtime compatibility issue was encountered in the host environment. Application execution and automated testing were performed inside the Ubuntu 24.04 Docker image to provide a consistent environment.</span></p><p><span>Separate Docker resources were used during integration testing to prevent changes to the main application database.</span></p><h2><span>Remaining Tasks</span></h2><ul><li><p><span>Merge the final develop branch into main.</span></p></li><li><p><span>Create the GitHub v1.0 release.</span></p></li><li><p><span>Complete the final project verification.</span></p></li><li><p><span>Prepare presentation slides and demo script.</span></p></li><li><p><span>Prepare and complete the Blackboard submission.</span></p></li></ul><h2><span>Current Status</span></h2><p><span>Application development, automated testing, continuous integration, documentation and Docker Hub publishing have been completed successfully.</span></p><p><span>The project is currently in the final release and submission preparation stage.</span></p><!--EndFragment-->
</body>
</html>## Week 3 - Application, Testing and Submission

**Period:** December 9–18, 2026

## Objectives

- Complete C++ application development.
- Implement PostgreSQL database integration and CRUD operations.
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

[[Successful CI Run](https://github.com/beratcakgoz/student-information-system/actions/runs/49100225430)](https://github.com/beratcakgoz/student-information-system/actions/runs/49100225430)

### Docker Hub

Published the completed application image with the following tags:

- beratcakgoz/sis-project-app:v1.0
- beratcakgoz/sis-project-app:latest

Verified anonymous image pulls, application startup without rebuilding, CRUD operations, database persistence and application logging.

[[Docker Hub Repository](https://hub.docker.com/r/beratcakgoz/sis-project-app)](https://hub.docker.com/r/beratcakgoz/sis-project-app)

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

- [[PR #25 - Database Connection and Student Schema](https://github.com/beratcakgoz/student-information-system/pull/25)](https://github.com/beratcakgoz/student-information-system/pull/25)
- [[PR #26 - Student CRUD Operations](https://github.com/beratcakgoz/student-information-system/pull/26)](https://github.com/beratcakgoz/student-information-system/pull/26)
- [[PR #27 - CLI, Validation and Logging](https://github.com/beratcakgoz/student-information-system/pull/27)](https://github.com/beratcakgoz/student-information-system/pull/27)
- [[PR #28 - Docker and Bash Integration](https://github.com/beratcakgoz/student-information-system/pull/28)](https://github.com/beratcakgoz/student-information-system/pull/28)
- [[PR #29 - Unit and Integration Tests](https://github.com/beratcakgoz/student-information-system/pull/29)](https://github.com/beratcakgoz/student-information-system/pull/29)
- [[PR #30 - GitHub Actions CI](https://github.com/beratcakgoz/student-information-system/pull/30)](https://github.com/beratcakgoz/student-information-system/pull/30)
- [[PR #31 - Documentation and Docker Hub](https://github.com/beratcakgoz/student-information-system/pull/31)](https://github.com/beratcakgoz/student-information-system/pull/31)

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