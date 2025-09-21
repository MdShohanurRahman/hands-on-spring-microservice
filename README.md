# Containerizing Microservices with Docker

This branch introduces **Docker** to package our microservices into lightweight, portable containers. 
This ensures that our applications run consistently across any environment, from a developer's laptop to a production Kubernetes cluster.

## What is Containerization?

Containerization is the process of packaging an application along with its required libraries, frameworks, and 
configuration into a single, standardized unit called a **container image**. This image can be run reliably anywhere a container runtime (like Docker) is present.

## Why Do We Need It? The "Works on My Machine" Problem

**Scenario:** A developer finishes a new feature for the `user-service` and says it's ready for testing.

**Without Containers:**
*   The tester tries to run the service but encounters errors due to a different JDK version.
*   The operations team struggles to deploy it because the production server has a different OS configuration.
*   Valuable time is wasted debugging environment inconsistencies instead of testing the feature.

**With Containers:**
*   The developer builds a Docker image for the `user-service`.
*   This image contains the exact JDK, OS layers, and application code needed.
*   The tester can run the *exact same image* on their machine.
*   The operations team can deploy the *exact same image* to production.
*   The application behaves identically everywhere. The problem is solved.

## Key Concepts

*   **Dockerfile:** A text file containing instructions on how to build a Docker image.
*   **Docker Image:** A lightweight, standalone, executable package that includes everything needed to run a piece of software.
*   **Docker Container:** A running instance of a Docker image.
*   **Multi-Stage Build:** A Docker build strategy that uses multiple intermediate images to keep the final production image small and secure.

## Project Changes

We will create a `Dockerfile` for each microservice. We will use multi-stage builds for optimal image size and security.

## How to Integrate

### 1. Create a Dockerfile for Each Service

Create a `Dockerfile` in the root directory of each service (`user-service/`, `department-service/`, `api-gateway/`, `config-server/`, `discovery-server/`).

**Example `user-service/Dockerfile`:**
```dockerfile
# Stage 1: Build the application
FROM maven:3.9-eclipse-temurin-21 AS builder
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests

# Stage 2: Create the final lightweight image
FROM eclipse-temurin:21-jre-jammy
WORKDIR /app

# Copy the built JAR from the builder stage
COPY --from=builder /app/target/*.jar app.jar

# Run the application as a non-root user for security
RUN useradd -m myuser
USER myuser

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### 2. Create `docker-compose.yml`
```yml
services:
  config-server:
    build: ./config-server # Replace with path to your Config Server Dockerfile
    ports:
      - "8888:8888"
    networks:
      - microservice-network
    environment:
      spring.profiles.active: native

  discovery-server:
    build: ./discovery-server # Replace with path to your Discovery Server Dockerfile
    ports:
      - "8761:8761"
    networks:
      - microservice-network
    depends_on:
      - config-server

  api-gateway:
    build: ./api-gateway # Replace with path to your API Gateway Dockerfile
    ports:
      - "8080:8080"
    networks:
      - microservice-network
    depends_on:
      - config-server
      - discovery-server

  microservice1:
    build: ./microservice1 # Replace with path to your microservice1 Dockerfile
    ports:
      - "8081:8080"
    networks:
      - microservice-network
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres1:5432/your_database_name
      SPRING_DATASOURCE_USERNAME: your_username
      SPRING_DATASOURCE_PASSWORD: your_password  
    depends_on:
      - discovery-server
      - postgres1
    volumes:
      - postgres_data1:/var/lib/postgresql/data  # Optional, for persistent storage (modify based on your needs)

  microservice2:
    build: ./microservice2 # Replace with path to your microservice2 Dockerfile
    ports:
      - "8082:8080"
    networks:
      - microservice-network
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres2:5432/your_database_name
      SPRING_DATASOURCE_USERNAME: your_username
      SPRING_DATASOURCE_PASSWORD: your_password  
    depends_on:
      - discovery-server
      - postgres2
    volumes:
      - postgres_data2:/var/lib/postgresql/data  # Optional, for persistent storage (modify based on your needs)

  postgres1:
    image: postgres:latest
    environment:
      POSTGRES_DB: your_database_name
      POSTGRES_USER: your_username
      POSTGRES_PASSWORD: your_password
    ports:
      - "5432:5432"
    networks:
      - microservice-network
    restart: unless-stopped

  postgres2:
    image: postgres:latest
    environment:
      POSTGRES_DB: your_database_name
      POSTGRES_USER: your_username
      POSTGRES_PASSWORD: your_password
    ports:
      - "5433:5432"
    networks:
      - microservice-network
    restart: unless-stopped

networks:
  microservice-network:
    driver: bridge

volumes:
  postgres_data1: {}  # Optional, empty driver definition for local storage
  postgres_data2: {}  # Optional, empty driver definition for local storage
```


### 3. Build and Run Services
```bash
    docker-compose up -d 
```

## Resources
* [Documentation](https://springdoc.org/)
* [Comprehensive Guide](https://www.baeldung.com/spring-cloud-gateway-integrate-openapi)

## Next Step
Implementing asynchronous communication with RabbitMQ, and Kafka. (Event-driven architecture)

* [Asynchronous communication](https://github.com/MdShohanurRahman/hands-on-spring-microservice/tree/async-communication)
