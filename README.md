# ecommerce-microservice

A scalable and modular e-commerce system built using Java microservices architecture.

## Architecture Overview

This project follows a microservices-based architecture, implementing core modules such as user authentication, product catalog management, and order processing. The services are independently deployable and communicate via REST and message queues for asynchronous processing.

### Services

* **Authentication Service**: Handles user registration, login, and secure access using JWT.
* **Product Service**: Manages product creation, updates, retrieval, and deletion.
* **Order Service**: Processes orders and handles stock validation and order status updates.
* **API Gateway**: Routes client requests to the appropriate microservice.

### Technology Stack

* Java 17+
* Spring Boot (Spring Web, Spring Security, Spring Data JPA)
* Spring Cloud Gateway (API Gateway)
* PostgreSQL (per service database)
* RabbitMQ (for async communication)
* Docker & Docker Compose (for containerization)
* Maven (or Gradle) for dependency management
* OpenAPI / Swagger for API documentation

## Concurrency Control

* **Pessimistic Locking**: Ensures data consistency in concurrent product updates or purchases using transactional control in JPA.

## Database Integration

Each service is connected to its own PostgreSQL instance:

* `auth-db` for the authentication service
* `product-db` for the product service
* `order-db` for the order service

The databases are normalized to ensure referential integrity and optimized queries.

## Communication Between Services

* **RESTful Communication**: Used for synchronous operations (e.g., API Gateway to downstream services).
* **Asynchronous Messaging (RabbitMQ)**:

  * Order Service sends stock validation requests to Product Service via message queues.
  * Product Service processes and responds through RabbitMQ.
  * Order Service updates the order status based on the result.

## Prerequisites

* Java 17 or higher
* Maven or Gradle
* Docker and Docker Compose
* RabbitMQ (can be run via Docker)
* PostgreSQL

## Running the Application

### Option 1: Docker Compose

1. Clone the repository:

```bash
git clone <repo-url>
cd ecommerce-microservice
```

2. Build and run all services:

```bash
docker-compose up --build
```

* API Gateway: `http://localhost:8080`
* RabbitMQ Management: `http://localhost:15672` (default user/pass: guest/guest)

### Option 2: Run Locally

1. Configure PostgreSQL databases for each service
2. Configure RabbitMQ (locally or via Docker)
3. Set environment variables or application.yml/properties for each service
4. Navigate to each service directory and run:

```bash
mvn spring-boot:run
```

(Or `./gradlew bootRun` if using Gradle)

## API Testing

* Import the included Postman collection to test all endpoints.
* Each service has Swagger UI enabled at `/swagger-ui.html`.
