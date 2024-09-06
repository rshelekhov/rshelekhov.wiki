I developed the backend for two high-performance applications: an SSO gRPC service and a REST API for a task tracking system. Both projects were implemented using Go (Golang) and PostgreSQL, which ensured high performance and reliability.

## Key Achievements and Features

### SSO gRPC Service
* Implemented a fully functional Single Sign-On (SSO) service using gRPC for fast and secure communication between microservices.
* Integrated PostgreSQL for user storage and management, ensuring data integrity and consistency.
* Configured and implemented CI/CD pipelines for automating deployment and testing processes.
* Developed integration and unit tests covering critical components, ensuring the service’s stability.

For more details please check [SSO gRPC](https://github.com/rshelekhov/sso) on Github.

### REST API for Task Tracking:
* Created a REST API for a task tracking system with a full set of CRUD operations, providing convenient task management.
* Integrated PostgreSQL for storing task data.
* Implemented CI/CD processes to automate deployment and maintain high code quality.

For more details please check [Reframed REST API](https://github.com/rshelekhov/reframed-app) on Github.

## Documentation
I also prepared Postman collections with examples of all available API requests, simplifying integration and testing for external teams:
* For the [SSO gRPC](https://www.postman.com/warped-crater-962061/workspace/grpc-sso) (including descriptions of request parameters, possible responses, and errors).
* For the [Reframed REST API](https://www.postman.com/warped-crater-962061/workspace/reframed) service.

## Deployment and Availability
Both services are deployed on a dev server and are available at the following addresses:
* SSO gRPC: [sso.reframedapp.com](sso.reframedapp.com)
* REST API: [reframedapp.com](reframedapp.com)

The dev server runs on [nginx-le](https://github.com/nginx-le/nginx-le) using an SSL certificate issued by Let's Encrypt, which provides a secure connection and protects data.
You can check that sending the requests to reframedapp.com via Postman or curl.

### CI/CD Processes
* Automated deployment to the dev server, ensuring rapid delivery of updates.
* Configured automatic test and linter runs before merging into main branches (dev and main), guaranteeing high code quality.
* Published Docker images to Docker Hub, simplifying deployment and project scaling.

## Development Plans
* Expanding the SSO gRPC service functionality by implementing a permissions management system, 2FA and integrating Redis for session storage.
* Experimenting with MongoDB in the REST API service to increase flexibility in data handling.