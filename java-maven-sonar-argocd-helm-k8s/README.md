# Jenkins CI/CD Pipeline with SonarQube, Docker, Kubernetes & Argo CD

An end-to-end CI/CD and GitOps implementation that automates building, code analysis, containerization, and deployment of a Java Spring Boot application.

## Project Overview

This project demonstrates how Jenkins can automate the CI pipeline and how Argo CD can manage Kubernetes deployments using a GitOps workflow.

Whenever the pipeline runs, Jenkins builds and packages the application using Maven, performs static code analysis with SonarQube, builds a Docker image, and pushes it to Docker Hub. It then updates the Kubernetes deployment manifest in GitHub. Argo CD monitors the repository and synchronizes the updated configuration with the Kubernetes cluster.

## Architecture

GitHub → Jenkins → Maven Build & Test → SonarQube Analysis → Docker Build & Push → Update Kubernetes Manifest → Argo CD → Kubernetes Deployment

## Technologies Used

- **CI/CD:** Jenkins
- **Build Tool:** Apache Maven
- **Code Quality:** SonarQube
- **Containerization:** Docker
- **Container Registry:** Docker Hub
- **Orchestration:** Kubernetes (K3s)
- **GitOps:** Argo CD
- **Version Control:** Git & GitHub
- **Application:** Java, Spring Boot

## Pipeline Workflow

1. **Source Code:** Jenkins works with the application source code hosted on GitHub.
2. **Build and Test:** Maven compiles the application, runs available tests, and packages it into a JAR file.
3. **Static Code Analysis:** SonarQube analyzes the source code for code quality issues.
4. **Docker Image:** Jenkins builds a Docker image and pushes it to Docker Hub using Jenkins credentials.
5. **Manifest Update:** Jenkins updates the image tag in the Kubernetes deployment manifest and pushes the change to GitHub.
6. **GitOps Deployment:** Argo CD detects the Git change and automatically synchronizes the application with the Kubernetes cluster.

## Repository Structure

```text
java-maven-sonar-argocd-helm-k8s/
│
├── spring-boot-app/
│   ├── src/
│   ├── Dockerfile
│   ├── JenkinsFile
│   └── pom.xml
│
├── spring-boot-app-manifests/
│   ├── deployment.yml
│   └── service.yml
│
├── Argo CD/
│   └── argocd-basic.yaml
│
└── README.md
```

## Deployment Environment

The implementation uses separate environments for CI, code analysis, and Kubernetes GitOps deployment:

- Jenkins runs on an AWS EC2 instance.
- SonarQube runs in a Docker container on an Ubuntu virtual machine.
- The application is deployed to a Kubernetes cluster running K3s.
- Argo CD runs separately and monitors the GitHub repository for manifest changes.

## Key Implementation Highlights

- Automated Maven build and packaging through Jenkins.
- Integrated SonarQube for static code analysis.
- Automated Docker image creation and publishing.
- Dynamic image tag updates in Kubernetes manifests.
- GitOps-based continuous deployment using Argo CD.
- Kubernetes deployment with two application replicas.
- Separate CI and Kubernetes deployment environments.

## Learning Outcomes

This project provided hands-on experience with CI/CD automation, Docker image management, Jenkins pipeline configuration, SonarQube integration, Kubernetes deployments, and GitOps practices using Argo CD.

## Acknowledgment

The Spring Boot application and initial project structure were adapted from the Jenkins Zero to Hero learning material by Abhishek Veeramalla. The CI/CD configuration, cloud deployment setup, integrations, and GitOps workflow were implemented and customized as part of this hands-on project.

