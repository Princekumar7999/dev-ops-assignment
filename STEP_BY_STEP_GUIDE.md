# Step-by-Step Guide: Advanced DevOps CI/CD Project

This document details the exact steps taken to create this project, satisfying the assignment requirements.

## 1. Project Initialization (Spring Boot)
- **Framework**: Spring Boot 3.2.1 (Java 17)
- **Scaffolding**: Created the project structure manually to have full control.
- **Dependencies (`pom.xml`)**:
    - `spring-boot-starter-web`: For building the REST API.
    - `spring-boot-starter-test`: For JUnit tests.
    - `maven-checkstyle-plugin`: To enforce Google's coding standards (Code Quality).
    - `dependency-check-maven`: To detect vulnerable dependencies (SCA).
    - `jacoco-maven-plugin`: To measure code coverage.

## 2. Application Logic
- **`DemoApplication.java`**: The main entry point.
- **`HelloController.java`**: A simple REST endpoint returning "Greetings from Spring Boot!".
- **`HelloControllerTest.java`**: Basic unit test to verify the endpoint validates 200 OK and expected string.

## 3. Containerization
- **Dockerfile**: Implemented a multi-stage build.
    - **Stage 1 (Build)**: Uses `maven:3.9.6-eclipse-temurin-17` to compile and package the application.
    - **Stage 2 (Runtime)**: Uses `eclipse-temurin:17-jre-alpine` for a lightweight, secure production image.
    - **Benefit**: Reduces image size as the source code and Maven are not included in the final image.

## 4. CI/CD Pipeline Design (GitHub Actions)
The pipeline is split into two workflows:
1.  **CI (`.github/workflows/ci.yml`)**: Triggered on push to `main`.
2.  **CD (`.github/workflows/cd.yml`)**: Triggered after successful CI.

### CI Workflow Stages:
1.  **Build & Unit Test**:
    - Sets up JDK 17.
    - Runs `mvn clean package` (Builds JAR).
    - Runs `mvn test` (Executes Unit Tests).
    - Runs `mvn checkstyle:check` (Enforces Code Quality).
2.  **Security Scans**:
    - Runs `owasp:dependency-check-maven` to scan libraries for CVEs (SCA).
3.  **Docker Build & Push**:
    - Build the Docker image.
    - Scans the image using **Trivy** (Container Security).
    - Pushes the image to Docker Hub (if secrets are configured).

### CD Workflow Stages:
1.  **Deploy**:
    - Sets up `kubectl`.
    - Simulates applying manifest files (`k8s/deployment.yaml`, `k8s/service.yaml`).

## 5. Kubernetes Configuration
- **`k8s/deployment.yaml`**: Defines a deployment with 1 replica and resource limits.
- **`k8s/service.yaml`**: Exposes the application via a LoadBalancer service.

## 6. How to Run Locally
1.  **Build**: `mvn clean package`
2.  **Run**: `java -jar target/demo-0.0.1-SNAPSHOT.jar`
3.  **Docker Run**:
    ```bash
    docker build -t devops-demo .
    docker run -p 8080:8080 devops-demo
    ```
