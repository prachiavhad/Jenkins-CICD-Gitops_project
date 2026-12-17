# Jenkins CI/CD Pipeline with SonarQube, Docker, Kubernetes & Argo CD

An end-to-end **CI/CD and GitOps implementation** that automates the building, code analysis, containerization, and deployment of a Java Spring Boot application using Jenkins, SonarQube, Docker, Kubernetes, and Argo CD.

This project demonstrates how DevOps tools work together to automate application delivery, improve code quality, and maintain consistent Kubernetes deployments through GitOps.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Architecture](#architecture)
- [Technologies Used](#technologies-used)
- [CI/CD Pipeline Workflow](#cicd-pipeline-workflow)
- [Repository Structure](#repository-structure)
- [Deployment Environment](#deployment-environment)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
  - [1. Clone the Repository](#1-clone-the-repository)
  - [2. Run the Application Locally](#2-run-the-application-locally)
  - [3. Build the Docker Image](#3-build-the-docker-image)
  - [4. Run the Docker Container](#4-run-the-docker-container)
- [Jenkins CI Pipeline](#jenkins-ci-pipeline)
- [SonarQube Integration](#sonarqube-integration)
- [Docker Image Publishing](#docker-image-publishing)
- [Kubernetes Deployment](#kubernetes-deployment)
- [Argo CD GitOps Deployment](#argo-cd-gitops-deployment)
- [Screenshots](#screenshots)
- [Key Implementation Highlights](#key-implementation-highlights)
- [Troubleshooting](#troubleshooting)
- [Learning Outcomes](#learning-outcomes)
- [Acknowledgment](#acknowledgment)

---

## Project Overview

The main objective of this project is to implement an automated CI/CD pipeline for a Java Spring Boot application and deploy it to a Kubernetes cluster using GitOps principles.

Whenever a Jenkins pipeline is executed:

1. Jenkins retrieves the application source code from GitHub.
2. Maven compiles the application, runs available tests, and packages it.
3. SonarQube performs static code analysis.
4. Jenkins builds a Docker image.
5. The Docker image is pushed to Docker Hub.
6. Jenkins updates the image tag in the Kubernetes deployment manifest stored in GitHub.
7. Argo CD monitors the GitHub repository and detects the manifest changes.
8. Argo CD automatically synchronizes the desired configuration with the Kubernetes cluster.
9. Kubernetes deploys the updated application.

The workflow reduces manual deployment activities and demonstrates an automated approach to application delivery.

## Architecture

The following diagram represents the complete CI/CD and GitOps workflow.

```mermaid
flowchart TD
    A["Developer"] --> B["GitHub Repository"]
    B --> C["Jenkins Pipeline"]
    C --> D["Maven Build & Test"]
    D --> E["SonarQube Code Analysis"]
    E --> F["Docker Build"]
    F --> G["Docker Hub"]
    G --> H["Update Kubernetes Manifest"]
    H --> I["GitHub GitOps Repository"]
    I --> J["Argo CD"]
    J --> K["Kubernetes Cluster (K3s)"]
    K --> L["Spring Boot Application"]
```

### Architecture Overview

- **GitHub:** Stores the application source code and Kubernetes manifests.
- **Jenkins:** Automates the CI pipeline.
- **Maven:** Builds and packages the Java application.
- **SonarQube:** Performs static code analysis.
- **Docker:** Packages the application into a container image.
- **Docker Hub:** Stores and distributes Docker images.
- **Argo CD:** Continuously monitors the Git repository and synchronizes Kubernetes resources.
- **K3s:** Provides the lightweight Kubernetes environment for application deployment.

## Technologies Used

| Category | Technology |
|---|---|
| Programming Language | Java |
| Framework | Spring Boot |
| Version Control | Git, GitHub |
| CI/CD Automation | Jenkins |
| Build Tool | Apache Maven |
| Code Quality | SonarQube |
| Containerization | Docker |
| Container Registry | Docker Hub |
| Container Orchestration | Kubernetes (K3s) |
| GitOps | Argo CD |
| Cloud Platform | AWS EC2 |
| Operating System | Ubuntu Linux |

## CI/CD Pipeline Workflow

### 1. Source Code Management

The Java Spring Boot application is maintained in GitHub.

Jenkins retrieves the source code from the configured repository during pipeline execution.

### 2. Build and Test

Maven is used to compile the Java application, execute available tests, and package the application into a JAR file.

```bash
mvn clean package
```

### 3. Static Code Analysis

SonarQube is integrated with Jenkins to analyze the source code.

The analysis helps identify:

- Bugs
- Code smells
- Potential vulnerabilities
- Code quality issues

### 4. Docker Image Creation

After the build and analysis stages, Jenkins builds a Docker image using the application's Dockerfile.

### 5. Docker Image Publishing

Jenkins authenticates with Docker Hub using configured Jenkins credentials and pushes the generated image to the registry.

Example image:

```text
adminprachi/spring-boot-app:19
```

### 6. Kubernetes Manifest Update

After publishing the Docker image, Jenkins updates the image tag in the Kubernetes deployment manifest.

The updated manifest is committed and pushed to GitHub.

### 7. GitOps Deployment

Argo CD continuously monitors the configured GitHub repository.

When it detects a change in the Kubernetes manifests, it synchronizes the desired configuration with the target Kubernetes cluster.

### 8. Kubernetes Application Deployment

Kubernetes deploys the updated application using the Deployment and Service resources.

The application is configured to run with two replicas.

---

## Repository Structure

```text
Jenkins-CICD-Gitops_Project/
│
├── README.md
│
├── screenshots/
│   ├── 01-architecture.png
│   ├── 02-jenkins-pipeline.png
│   ├── 03-jenkins-success.png
│   ├── 04-sonarqube.png
│   ├── 05-dockerhub.png
│   ├── 06-github-manifest.png
│   ├── 07-argocd.png
│   ├── 08-kubernetes-pods.png
│   └── 09-live-application.png
│
└── java-maven-sonar-argocd-helm-k8s/
    │
    ├── spring-boot-app/
    │   ├── src/
    │   ├── Dockerfile
    │   ├── JenkinsFile
    │   └── pom.xml
    │
    └── spring-boot-app-manifests/
        ├── deployment.yml
        └── service.yml
```

## Deployment Environment

The project uses separate environments for CI/CD automation, code analysis, and Kubernetes deployment.

| Environment | Configuration | Purpose |
|---|---|---|
| AWS EC2 - 1 | Ubuntu Linux | Jenkins, Maven and Docker |
| Ubuntu VM | Docker | SonarQube Community Edition |
| AWS EC2 - 2 | K3s Kubernetes | Spring Boot application deployment |
| AWS EC2 - 3 | K3s + Argo CD | GitOps continuous deployment |

### Infrastructure Flow

- Jenkins runs on an AWS EC2 instance.
- SonarQube runs inside a Docker container on an Ubuntu virtual machine.
- Argo CD runs on a separate K3s cluster.
- The target K3s cluster hosts the Spring Boot application.
- Argo CD connects to the target Kubernetes cluster and manages application deployments.

---

## Prerequisites

Before starting the project, ensure you have the following tools installed:

- Java JDK
- Apache Maven
- Git
- Docker
- kubectl
- A Kubernetes cluster (K3s or another supported distribution)
- Jenkins
- SonarQube
- Argo CD

You will also need:

- A GitHub account and repository.
- A Docker Hub account.
- An AWS account if you want to reproduce the cloud deployment.
- Appropriate permissions and network connectivity between the services.

---

## Getting Started

### 1. Clone the Repository

Clone the project to your local machine.

```bash
git clone https://github.com/prachiavhad/Jenkins-CICD-Gitops_project.git
```

Navigate to the project directory:

```bash
cd Jenkins-CICD-Gitops_project
```

Navigate to the Spring Boot application:

```bash
cd java-maven-sonar-argocd-helm-k8s/spring-boot-app
```

### 2. Run the Application Locally

Verify Java and Maven installations:

```bash
java -version
mvn -version
```

Build the application:

```bash
mvn clean package
```

After a successful build, Maven generates the application JAR file inside the `target` directory.

Run the application:

```bash
java -jar target/*.jar
```

By default, the Spring Boot application can be accessed at:

```text
http://localhost:8080
```

Keep the terminal running while testing the application.

### 3. Build the Docker Image

Navigate to the Spring Boot application directory containing the Dockerfile.

Build the Docker image:

```bash
docker build -t adminprachi/spring-boot-app:latest .
```

Verify the image:

```bash
docker images
```

### 4. Run the Docker Container

Run the application inside a Docker container:

```bash
docker run -d -p 8080:8080 --name spring-boot-app adminprachi/spring-boot-app:latest
```

Verify the running container:

```bash
docker ps
```

Access the application:

```text
http://localhost:8080
```

To stop the container:

```bash
docker stop spring-boot-app
```

To remove the container:

```bash
docker rm spring-boot-app
```

---

## Jenkins CI Pipeline

Jenkins is responsible for automating the Continuous Integration process.

The pipeline is configured using a Jenkinsfile stored with the application source code.

### Jenkins Configuration

Configure the following in Jenkins:

1. Install the required Jenkins plugins.
2. Configure JDK and Maven.
3. Configure Docker access for Jenkins.
4. Configure the GitHub repository.
5. Configure SonarQube integration.
6. Add the required credentials in Jenkins.
7. Create a Pipeline job using Pipeline from SCM.
8. Configure the Git repository URL and Jenkinsfile path.

Jenkins credentials are used for secure authentication with external services.

### Pipeline Stages

The pipeline includes the following major stages:

- Git Checkout
- Maven Build
- SonarQube Analysis
- Docker Build
- Docker Hub Push
- Update Kubernetes Deployment Manifest
- Git Commit and Push

### Jenkinsfile Location

```text
java-maven-sonar-argocd-helm-k8s/spring-boot-app/JenkinsFile
```

Once configured, execute the Jenkins pipeline to build the application and publish the Docker image.

---

## SonarQube Integration

SonarQube is integrated with Jenkins to perform static code analysis during the CI pipeline.

The SonarQube server runs in a Docker container on an Ubuntu virtual machine.

Jenkins connects to SonarQube using the configured server URL and authentication credentials.

The analysis results can be viewed in the SonarQube dashboard.

---

## Docker Image Publishing

After a successful build and code analysis, Jenkins creates a Docker image.

The image is pushed to Docker Hub.

Example:

```text
adminprachi/spring-boot-app:19
```

The image tag is used in the Kubernetes deployment manifest to identify the application version to deploy.

Docker Hub acts as the container image registry.

---

## Kubernetes Deployment

The application is deployed to a Kubernetes cluster running K3s.

The project contains two Kubernetes manifest files:

- `deployment.yml` – Defines the application Deployment and container configuration.
- `service.yml` – Exposes the application through a Kubernetes NodePort Service.

### Deployment Configuration

The Deployment is configured with two replicas.

Example:

```yaml
spec:
  replicas: 2
```

### Apply Kubernetes Manifests Manually

For a manual deployment, connect to your target Kubernetes cluster and navigate to the manifests directory.

Apply the Deployment:

```bash
sudo k3s kubectl apply -f deployment.yml
```

Apply the Service:

```bash
sudo k3s kubectl apply -f service.yml
```

Check the Deployment:

```bash
sudo k3s kubectl get deployments
```

Check the Pods:

```bash
sudo k3s kubectl get pods
```

Check the Services:

```bash
sudo k3s kubectl get svc
```

Check the deployed container image:

```bash
sudo k3s kubectl get pods -o custom-columns=NAME:.metadata.name,IMAGE:.spec.containers[0].image,STATUS:.status.phase
```

### Access the Application

The Kubernetes Service uses NodePort `31899` in the current deployment.

Access the application using:

```text
http://<EC2-PUBLIC-IP>:31899
```

Ensure that the EC2 Security Group allows inbound TCP traffic on the configured NodePort from your permitted client IP.

---

## Argo CD GitOps Deployment

Argo CD manages the Continuous Deployment process using GitOps principles.

The Argo CD application is configured with:

| Configuration | Value |
|---|---|
| Application Name | `spring-boot-app` |
| Repository | `Jenkins-CICD-Gitops_project` |
| Branch | `main` |
| Manifest Path | `java-maven-sonar-argocd-helm-k8s/spring-boot-app-manifests` |
| Destination Namespace | `default` |
| Sync Policy | Automated |
| Self Heal | Enabled |

### GitOps Workflow

1. Jenkins builds and pushes a new Docker image.
2. Jenkins updates the image tag in `deployment.yml`.
3. Jenkins commits and pushes the updated manifest to GitHub.
4. Argo CD detects the Git repository change.
5. Argo CD synchronizes the Kubernetes manifests.
6. Kubernetes updates the application deployment.
7. The new application version becomes available.

### Verify Argo CD Application

Connect to the Argo CD server and log in using your configured CLI access.

Check the application:

```bash
argocd app get spring-boot-app
```

Check synchronization and health status.

Expected status:

```text
Sync Status: Synced
Health Status: Healthy
```

### Verify Kubernetes Deployment

On the target K3s cluster:

```bash
sudo k3s kubectl get pods
```

Expected result:

```text
NAME                               READY   STATUS
spring-boot-app-xxxxxxxxxx-xxxxx   1/1     Running
spring-boot-app-xxxxxxxxxx-xxxxx   1/1     Running
```

The exact pod names will differ.

---

## Screenshots

The following screenshots demonstrate the implementation and deployment workflow.

### 1. CI/CD Architecture

![CI/CD Architecture](screenshots/01-architecture.png)

### 2. Jenkins Pipeline

![Jenkins Pipeline](screenshots/02-jenkins-pipeline.png)

### 3. Successful Jenkins Build

![Jenkins Successful Build](screenshots/03-jenkins-success.png)

### 4. SonarQube Dashboard

![SonarQube Dashboard](screenshots/04-sonarqube.png)

### 5. Docker Hub Image

![Docker Hub Image](screenshots/05-dockerhub.png)

### 6. GitHub Deployment Manifest

![GitHub Deployment Manifest](screenshots/06-github-manifest.png)

### 7. Argo CD Application Status

![Argo CD Application](screenshots/07-argocd.png)

### 8. Kubernetes Running Pods

![Kubernetes Pods](screenshots/08-kubernetes-pods.png)

### 9. Live Spring Boot Application

![Live Spring Boot Application](screenshots/09-live-application.png)

---

## Key Implementation Highlights

- Automated CI/CD pipeline using Jenkins.
- Maven-based Java application build and packaging.
- SonarQube integration for static code analysis.
- Automated Docker image creation and publishing.
- Secure credential management using Jenkins credentials.
- Automated Kubernetes manifest updates through Jenkins.
- GitOps-based continuous deployment using Argo CD.
- Kubernetes deployment using K3s.
- Application deployment with two replicas.
- Separate environments for CI, code analysis, and Kubernetes deployment.
- Automated synchronization between GitHub and Kubernetes through Argo CD.

---

## Troubleshooting

Some common issues encountered while implementing the project:

| Issue | Possible Solution |
|---|---|
| Jenkins build failure | Check Maven configuration, Jenkins logs, and dependencies. |
| SonarQube connection failure | Verify SonarQube availability and Jenkins connectivity. |
| Docker permission denied | Verify Docker permissions for the Jenkins user. |
| Docker image pull failure | Check the image name, tag, and registry access. |
| Kubernetes Pod ImagePullBackOff | Verify the image reference in `deployment.yml`. |
| Argo CD OutOfSync | Refresh the application and inspect the Git manifest changes. |
| Application not accessible | Verify NodePort, Service, EC2 Security Group, and public IP. |

---

## Learning Outcomes

Through this hands-on project, I gained practical experience with:

- Building automated CI/CD pipelines using Jenkins.
- Managing Java application builds using Maven.
- Integrating SonarQube for code quality analysis.
- Containerizing applications using Docker.
- Publishing Docker images to Docker Hub.
- Deploying applications on Kubernetes.
- Managing Kubernetes resources using YAML manifests.
- Implementing GitOps workflows using Argo CD.
- Integrating GitHub with Jenkins and Argo CD.
- Troubleshooting cloud infrastructure, networking, and deployment issues on AWS EC2.

---

## Acknowledgment

The Spring Boot application and initial project structure were adapted from the **Jenkins Zero to Hero** learning material by [Abhishek Veeramalla](https://github.com/iam-veeramalla).

The CI/CD configuration, cloud deployment setup, integrations, and GitOps workflow were implemented and customized as part of this hands-on project.

---

## Author

**Prachi Avhad**

GitHub: [prachiavhad](https://github.com/prachiavhad)

LinkedIn: [Connect with me](https://www.linkedin.com/)

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback!
