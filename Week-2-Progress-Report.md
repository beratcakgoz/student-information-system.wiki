## Reporting Period

December 2–8, 2026

## Objectives

The main objective of Week 2 was to configure Docker containers, establish PostgreSQL infrastructure, complete Bash orchestration scripts and publish the initial application image to Docker Hub.

## Completed Tasks

- Configured PostgreSQL using the official Docker image.
- Created a private Docker bridge network.
- Configured a named volume for database persistence.
- Implemented database readiness checks using pg_isready.
- Created the initial C++ application and CMake configuration.
- Completed the application Dockerfile.
- Prepared the .env.example configuration file.
- Completed start.sh, stop.sh and status.sh.
- Implemented startup error handling and resource cleanup.
- Verified repeated script execution.
- Published the initial application image to Docker Hub.
- Updated README.md with system usage instructions and the Docker Hub link.

## Testing and Verification

| Test | Result |
|---|---|
| C++ application build | Passed |
| Docker image build | Passed |
| PostgreSQL readiness | Passed |
| Container communication | Passed |
| Container and network reuse | Passed |
| Repeated startup and shutdown | Passed |
| Database persistence | Passed |
| Startup failure cleanup | Passed |
| Bash syntax checks | Passed |
| ShellCheck | Passed |
| Docker Hub image push | Passed |
| Anonymous image pull | Passed |
| Published image execution | Passed |

## GitHub Activity

| Activity | Target | Completed |
|---|---:|---:|
| Meaningful commits | 8+ | 9 |
| Issues | 4 | 4 |
| Docker/Bash-related pull requests | 4+ | 4 |
| Self-reviews | 2+ | 4 |
| Closed issues | 4 | 4 |
| Merged feature pull requests | 4 | 4 |

All Week 2 issues have been completed and moved to Done on the GitHub Project board.

## Completed Issues

- #8 - Set up PostgreSQL and Docker infrastructure
- #9 - Prepare C++ application and Docker image
- #10 - Complete Bash orchestration scripts
- #11 - Publish Docker image and verify system

## Pull Requests

- #12 - PostgreSQL and Docker infrastructure
- #13 - C++ application and Docker image
- #14 - Bash orchestration scripts
- #15 - Docker Hub publishing and documentation

## Docker Hub

The initial application image is publicly available.

- Repository: [beratcakgoz/sis-project-app](https://hub.docker.com/r/beratcakgoz/sis-project-app)
- Tag: latest
- Platform: linux/amd64
- Visibility: Public

The image was successfully pulled and executed without Docker Hub authentication.

## Challenges and Solutions

- Database readiness was handled using pg_isready before starting the application.
- Repeated script execution was supported by checking existing Docker resources.
- Startup failures were handled using trap and resource cleanup.
- Database persistence was verified by removing and recreating the PostgreSQL container.

## Next Week's Plan

- Implement PostgreSQL connectivity using libpqxx.
- Develop student CRUD operations in C++.
- Implement transaction management.
- Add input validation, error handling and logging.
- Develop unit and integration tests.
- Configure GitHub Actions CI.
- Complete reset.sh and push.sh.
- Complete project documentation.
- Publish the final Docker image and create the v1.0 release.
- Prepare presentation slides and live demonstration.

## Overall Status

All planned technical tasks for Week 2 have been completed successfully. The Docker infrastructure, Bash orchestration scripts and initial application image are ready for Week 3 development.