# Advanced DevOps CI/CD Project

A production-grade CI/CD pipeline for a Spring Boot application using GitHub Actions, demonstrating DevSecOps principles, Code Quality gates, and Containerization.

## Project Overview
This project illustrates a complete automated software delivery pipeline:
1.  **Source**: Java Spring Boot Application.
2.  **CI**: GitHub Actions (Build, Test, Lint, Security Scan).
3.  **Artifact**: Docker Image pushed to Docker Hub.
4.  **CD**: Kubernetes manifests for deployment.

## Prerequisites
- Java 17+
- Maven
- Docker
- GitHub Account (for Actions)

## Setup
### 1. Secrets Configuration
In your GitHub Repository > Settings > Secrets and variables > Actions, add:
- `DOCKERHUB_USERNAME`: Your Docker Hub username.
- `DOCKERHUB_TOKEN`: Your Docker Hub access token.

### 2. Local Execution
```bash
# Build the project
mvn clean package

# Run the application
java -jar target/demo-0.0.1-SNAPSHOT.jar
```

### 3. Docker Execution
```bash
docker build -t devops-demo .
docker run -p 8080:8080 devops-demo
```

## Pipeline Stages
| Stage | Tool | Purpose |
|-------|------|---------|
| **Linting** | Maven Checkstyle | Enforce coding standards (Google Style). |
| **Unit Tests** | JUnit 5 | Verify business logic matches requirements. |
| **SCA** | OWASP Dependency Check | Detect known vulnerabilities in dependencies. |
| **Container Security** | Trivy | Scan the final Docker image for OS/Library vulnerabilities. |
| **Build & Push** | Docker | Package and publish the secure artifact. |
| **DAST (CD)** | OWASP ZAP | (Simulated) Scan running application for runtime vulnerabilities. |

See [STEP_BY_STEP_GUIDE.md](STEP_BY_STEP_GUIDE.md) for a detailed implementation walkthrough.
