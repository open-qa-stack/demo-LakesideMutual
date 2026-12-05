# ![Lakeside Mutual Logo](./resources/logo-32x32.png) Lakeside Mutual

Lakeside Mutual is a fictitious insurance company which serves as a sample application to demonstrate microservices and domain-driven design. The company provides several digital services to its customers and its employees. [Microservice API Patterns (MAP)](https://microservice-api-patterns.org/) are applied in the application backends (see [MAP.md](./MAP.md)).

## Architecture Overview
The following diagram shows an overview of the core components that are the building blocks for the services Lakeside Mutual provides to its customers and its employees:

![Lakeside Mutual](./resources/overview-diagram.png)

The following sections contain a short description of each service:

- **[Customer Core](customer-core)**  
  The Customer Core backend is a [Spring Boot](https://projects.spring.io/spring-boot/) application that manages the personal data about
  individual customers. It provides this data to the other backend services through an HTTP resource API.

- **[Customer Self-Service Backend](customer-self-service-backend)**  
  The Customer Self-Service backend is a [Spring Boot](https://projects.spring.io/spring-boot/) application that
  provides an HTTP resource API for the Customer Self-Service frontend. 

- **[Customer Self-Service Frontend](customer-self-service-frontend)**  
  The Customer Self-Service frontend is a [React](https://reactjs.org/) application that allows users to register themselves, view their current insurance policy and change their address.
  
- **[Customer Management Backend](customer-management-backend)**  
  The Customer Management backend is a [Spring Boot](https://projects.spring.io/spring-boot/) application that
  provides an HTTP resource API for the Customer Management frontend and the Customer Self-Service frontend. In addition, [WebSockets](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API) are used to implement the chat feature to deliver chat messages in realtime between the callcenter agent using the Customer Management frontend and the Customer logged into the Self-Service frontend.

- **[Customer Management Frontend](customer-management-frontend)**  
  The Customer Management frontend is a [React](https://reactjs.org/) application that allows Customer-Service operators to interact with customers and help them resolve issues related to Lakeside Mutual's insurance products.

- **[Policy Management Backend](policy-management-backend)**  
  The Policy Management backend is a [Spring Boot](https://projects.spring.io/spring-boot/) application that provides an HTTP resource API for the Customer Self-Service frontend and the Policy Management frontend. It also sends a message (via [ActiveMQ](http://activemq.apache.org/) messaging) to the Risk Management Server whenever an insurance policy is created / updated.

- **[Policy Management Frontend](policy-management-frontend)**  
  The Policy Management frontend is a [Vue.js](https://vuejs.org/) application that allows Lakeside Mutual employees to view and manage the insurance policies of individual customers.

- **[Risk Management Server](risk-management-server)**  
  The Risk-Management server is a [Node.js](https://nodejs.org) application that gathers data about customers / policies and can generate a customer data report on demand.

- **[Risk Management Client](risk-management-client)**  
  The Risk-Management client is a command-line tool built with [Node.js](https://nodejs.org). It allows the
  professionals of Lakeside Mutual to periodically download a customer data report which helps them during risk assessment.

- **[Spring Boot Admin](spring-boot-admin)**  
  [Spring Boot Admin](https://github.com/codecentric/spring-boot-admin) is an open source software for managing and monitoring Spring Boot applications. It *is* a Spring Boot application too. Usage within the Lakeside Mutual services is optional and only included for convenience with all security disabled.
  
The backends use Domain-Driven Design (DDD) to structure their domain (business) logic and their service-internal logical layers. To do so, they use marker interfaces defined in this [Domain-Driven Design Library](https://github.com/Microservice-API-Patterns/DDD-Library).

To learn more about individual components, please have a look at the README file in the corresponding subfolder.

## Getting started 

Detailed setup instructions can be found in each application's README file. To conveniently start all applications, the `run_all_applications` scripts can be used. Alternatively, to start a minimal subset of applications, i.e., the Customer Management Applications and the Customer Core, use the `run_customer_management_applications` script.


1. Make sure you have [Java 21 or higher](https://adoptium.net/) installed.
1. Install [Node](https://nodejs.org/en/). Version 12 or later is required. You can check the currently installed version by running `node --version`.
1. Install Python. We don't use Python ourselves, but some Node.js packages require native addons that are built using node-gyp, which requires Python. See the [node-gyp README for details on which Python version to install](https://github.com/nodejs/node-gyp#on-unix).
1. Install Maven (see [https://maven.apache.org](https://maven.apache.org) for installation instructions).
1. Run the `run_all_applications` script suitable for your platform. Note that the frontend applications might be running before the backends are ready. In that case, just reload the page in the browser.

If the script exits, one of the applications could not be started. For troubleshooting, we recommend to start the applications individually. Note that you don't need to start all applications. The overview diagram above can be used to figure out the dependencies of each service. 

The following table lists all the ports that have to be free for each component to work correctly. If you need to change any of these ports, please
consult the README of the corresponding component:

| Component  | Ports |
| ---------- | ----- |
| [Customer Self-Service Backend](customer-self-service-backend) | 8080 (HTTP resource API) |
| [Policy Management Backend](policy-management-backend) | 8090 (HTTP resource API)<br/>61613 (ActiveMQ broker)<br/>61616 (ActiveMQ broker) |
| [Customer Management Backend](customer-management-backend) | 8100 (HTTP resource API) |
| [Customer Core](customer-core) | 8110 (HTTP resource API) |
| [Customer Self-Service Frontend](customer-self-service-frontend) | 3000 (Web server) |
| [Policy Management Frontend](policy-management-frontend) | 3010 (Web server) |
| [Customer Management Frontend](customer-management-frontend) | 3020 (Web server) |
| [Risk Management Server](risk-management-server) | 50051 (gRPC server) |
| [Risk Management Client](risk-management-client) | - (CLI Client) |
| [Spring Boot Admin](spring-boot-admin) | 9000 (Web server) |

## Docker

All projects come with Dockerfiles that can be used to run the services as Docker containers. The [docker-compose.yml](./docker-compose.yml) builds and starts all applications, and their PostgreSQL database, in a single command:

```sh
docker compose up --build -d
```

With Podman, run `podman compose up --build -d` instead. Note that building the images takes some time: without caches, a recent build took about 6 minutes on a development machine.

Once started, the frontends answer on ports 3000, 3010 and 3020, and the backends serve their OpenAPI contract on `/v3/api-docs` (for instance [http://localhost:8110/v3/api-docs](http://localhost:8110/v3/api-docs)). The sign-in page of the Customer Self-Service frontend, on port 3000, offers a demo account.

To stop everything and remove the containers with the volumes they created, the database's included:

```sh
docker compose down -v
```

## Data Stores

Each backend service has its own data store. With [docker-compose.yml](./docker-compose.yml), the Spring-JPA based backends keep their data in a PostgreSQL 16 container, one database per service: `customercore`, `customerselfservice`, `customermanagement` and `policymanagement`, which [postgres/init.sql](./postgres/init.sql) creates on the first start. The container is exposed on port 5433 of the host, as `postgresql://lakeside:lakeside@localhost:5433/<database>` — demo values for a local machine only. Each backend recreates its tables and reloads its sample data every time it starts, so every start begins from the same data: nothing written before a restart is kept.

Started without Docker, the backends use the H2 relational database, and all data is lost during restarts; please see the individual README files to enable durable persistency. The backend services also contain the H2 Console to browse the database. It can be found at `/console`. For example, for the Customer Core, the address is [http://localhost:8110/console](http://localhost:8110/console).

## Frequently Asked Questions and Troubleshooting

See our [FAQ](./FAQ.md) for more information on running the applications and the [IDE instructions](./IDE_INSTRUCTIONS.md) page to get started with IntelliJ IDEA, Eclipse and Visual Studio Code.

## Changes in this fork

This repository is a fork of the original Lakeside Mutual sample application, taken at its commit `357ca2d`, so that it still builds and runs, and keeps its data in PostgreSQL. Lakeside Mutual is a third-party, fictitious company, and the application stays under the Eclipse Public License v 2.0. The changes on top of that commit:

| Files | Change | Why |
|---|---|---|
| The `Dockerfile` of `customer-core`, `customer-management-backend`, `customer-self-service-backend`, `policy-management-backend` and `spring-boot-admin` | Build and run on `eclipse-temurin:21-jdk` instead of `openjdk:21-slim-buster`. | The `openjdk:21-slim-buster` image is no longer published: no Java service could be built. |
| The `pom.xml` of the four Spring-JPA backends | Remove the `jcenter.bintray.com` repository. | That repository is shut down: a build without a local Maven cache failed to resolve dependencies through it. |
| The `pom.xml` of the four Spring-JPA backends | Add the PostgreSQL driver at runtime. | The backends connect to PostgreSQL when started with Docker. |
| `docker-compose.yml`, `postgres/init.sql` | Add a PostgreSQL 16 container with one database per backend, point each backend at its database, and restart a backend that fails while the database starts. | The data of the backends can be read from outside the containers, which an in-memory database does not allow. |

A workflow, [start](.github/workflows/start.yml), builds every image from scratch, starts the application, checks that its frontends, its contracts and its databases answer, then stops it and removes its volumes, on every pull request.

## License

This project is made available under the Eclipse Public License v 2.0. See the [LICENSE](LICENSE.md) file for the full license.
