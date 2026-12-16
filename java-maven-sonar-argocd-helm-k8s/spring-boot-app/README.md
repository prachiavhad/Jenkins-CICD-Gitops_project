# Spring Boot Application

A Java-based Spring Boot web application used as the application component of my Jenkins CI/CD and GitOps deployment project.

## Application Overview

The application follows the Spring MVC architecture. It uses a controller to provide application data to the HTML view.

## Technologies

- Java
- Spring Boot
- Maven
- Docker
- Kubernetes

## Run Locally

**Prerequisites:** Java and Maven installed.

Clone the repository:

```bash
git clone https://github.com/prachiavhad/Jenkins-CICD-Gitops_project.git
```

Navigate to the application directory:

```bash
cd Jenkins-CICD-Gitops_project/java-maven-sonar-argocd-helm-k8s/spring-boot-app
```

Build the application:

```bash
mvn clean package
```

Run the generated JAR:

```bash
java -jar target/spring-boot-web.jar
```

Access the application at:

```text
http://localhost:8080
```

## Build and Run with Docker

Build the Docker image:

```bash
docker build -t spring-boot-app:v1 .
```

Run the container:

```bash
docker run -d -p 8080:8080 --name spring-boot-app spring-boot-app:v1
```

Access the application at `http://localhost:8080`.

## CI/CD Integration

This application is integrated into a Jenkins pipeline that:

1. Builds and packages the application using Maven.
2. Performs static code analysis using SonarQube.
3. Builds and pushes the Docker image to Docker Hub.
4. Updates the Kubernetes deployment manifest in GitHub.
5. Uses Argo CD to synchronize the updated deployment with Kubernetes.

See the main project [README](../README.md) for the complete CI/CD and GitOps workflow.

## Acknowledgment

The initial Spring Boot application structure was adapted from Abhishek Veeramalla's Jenkins Zero to Hero learning material and customized for this hands-on CI/CD project.
