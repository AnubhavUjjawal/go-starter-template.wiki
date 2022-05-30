Welcome to the go-starter-template wiki! This project is in WIP.

The main inspiration to create such a starter template is to ensure the following is already baked in when starting off:
- Code coverage of more than 90% with unit tests.
- GRPC allowed for sync communication between microservices.
- HTTP server for exposing public APIs.
- Integration with a queue (through a common interface) allowed for SAGA or async communication between microservices.
- Example of doing proper instrumentation and telemetry (open telemetry).
- Example of interacting with Storage (database as well as object).
- Proper README.
- Proper example of using timeouts, rate-limiting, and retries.
- Deployment files (Building Dockerfile, deploying to prod file as well). You need not go to your cloud provider UI to deploy your service.
- Scripts to get all related links (Cloud provider dashboard link for the service, logs dashboard link, metrics dashboard link)
- Git hooks for testing code staged for commit (formatting, testing). This hook can have scripts to disallow some anti-patterns such as not adding telemetry or not writing documentation for your methods if required.
