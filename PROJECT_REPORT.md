# Project Report: Advanced DevOps CI/CD

**Name:** [Your Name]
**Student ID:** [Your ID]

## 1. Problem Background & Motivation
In modern software delivery, manual deployments and skipped security checks lead to unreliable releases and security vulnerabilities. This project aims to solve this by automating the entire lifecycle of a Java application using a "Shift-Left" security approach.

## 2. Application Overview
The core application is a **Spring Boot** REST service.
- **Language**: Java 17
- **Build Tool**: Maven
- **Functionality**: A simple HTTP API to demonstrate the pipeline flow.

## 3. CI/CD Architecture
*(Insert Diagram Here - e.g., GitHub -> CI(Build, Test, Scan) -> Docker Hub -> CD(K8s))*

## 4. Pipeline Design & Stages
### Continuous Integration (CI)
- **Linting**: Uses Checkstyle to prevent technical debt.
- **Testing**: automated unit tests to prevent regressions.
- **Security**:
    - **SCA**: OWASP Dependency Check scans `pom.xml` dependencies.
    - **Container Scan**: Trivy scans the built Docker image.

### Continuous Deployment (CD)
- **Trigger**: Run only on successful CI on `main` branch.
- **Action**: Applies Kubernetes manifests to the target cluster.

## 5. Security & Quality Controls
- **Quality Gate**: The build fails if Unit Tests fail or if Code Style violations exceed the threshold.
- **Security Gate**: Vulnerabilities found by Trivy/OWASP rely on configured thresholds (currently set to non-blocking for demo purposes, but reporting critical issues).

## 6. Results & Observations
- The pipeline successfully builds the artifact `devops-demo:latest`.
- Security scans successfully identify (simulated) vulnerabilities if present.
- The separation of CI and CD ensures that only valid code reaches the deployment stage.

## 7. Limitations & Improvements
- **Current Limitation**: Deployment is a "dry run" simulation.
- **Improvement**: Integrate with a real Kubernetes cluster (EKS/GKE) and implement ArgoCD for GitOps-style deployment.
