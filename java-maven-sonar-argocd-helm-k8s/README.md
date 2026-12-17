# Jenkins CI/CD Pipeline with SonarQube, Docker, Kubernetes & Argo CD

An end-to-end **CI/CD and GitOps implementation** that automates the build, code analysis, containerization, and deployment of a Java Spring Boot application using Jenkins, Maven, SonarQube, Docker, Kubernetes (K3s), and Argo CD.

This project demonstrates how Continuous Integration and GitOps-based Continuous Deployment work together to automate application delivery across separate infrastructure environments hosted on AWS EC2 and VMware Ubuntu.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Project Architecture](#project-architecture)
- [Infrastructure Overview](#infrastructure-overview)
- [Technologies Used](#technologies-used)
- [CI/CD Pipeline Workflow](#cicd-pipeline-workflow)
- [GitOps Deployment Workflow](#gitops-deployment-workflow)
- [Repository Structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Jenkins Pipeline Configuration](#jenkins-pipeline-configuration)
- [SonarQube Integration](#sonarqube-integration)
- [Docker Image Management](#docker-image-management)
- [Kubernetes Deployment](#kubernetes-deployment)
- [Argo CD Configuration](#argo-cd-configuration)
- [Accessing the Application](#accessing-the-application)
- [Key Implementation Highlights](#key-implementation-highlights)
- [Troubleshooting](#troubleshooting)
- [Learning Outcomes](#learning-outcomes)
- [Acknowledgment](#acknowledgment)

---

## Project Overview

The objective of this project is to implement an automated CI/CD pipeline for a Java Spring Boot application and deploy it to Kubernetes using GitOps principles.

The implementation separates Continuous Integration and Continuous Deployment responsibilities.

**Continuous Integration (CI)** is managed by Jenkins. It builds the Java application, performs code quality analysis using SonarQube, creates a Docker image, and pushes the image to Docker Hub. Jenkins then updates the Kubernetes deployment manifest in GitHub with the newly generated image tag.

**Continuous Deployment (CD)** is managed by Argo CD. It monitors the GitHub repository, detects changes in Kubernetes manifests, and automatically synchronizes the desired application configuration with the target Kubernetes cluster.

The application runs on a K3s Kubernetes cluster with two replicas and is exposed through a NodePort Service.

### Project Objectives

- Automate application building and testing using Jenkins and Maven.
- Integrate SonarQube for static code analysis.
- Containerize the application using Docker.
- Publish versioned Docker images to Docker Hub.
- Automate Kubernetes manifest updates through Jenkins.
- Implement GitOps-based deployment using Argo CD.
- Deploy and manage the application on Kubernetes.

---

## Project Architecture

The following architecture represents the actual infrastructure and communication flow implemented in this project.

### Complete CI/CD and GitOps Architecture

<img width="2128" height="4354" alt="image" src="https://github.com/user-attachments/assets/1ea7d1d7-ab88-414a-ac40-37efbf440eef" />

### Architecture Explanation

The project uses separate environments for CI, code analysis, GitOps management, and application deployment.

1. **GitHub:** Stores the Spring Boot application source code, Jenkinsfile, and Kubernetes deployment manifests.
2. **Jenkins EC2:** Runs Jenkins, Maven, and Docker to automate the CI pipeline.
3. **SonarQube VM:** Runs SonarQube Community Edition inside a Docker container on VMware Ubuntu.
4. **Docker Hub:** Stores the versioned application Docker images.
5. **Argo CD EC2:** Runs K3s and Argo CD to monitor GitHub and manage GitOps synchronization.
6. **Target Kubernetes EC2:** Runs a separate K3s cluster hosting the Spring Boot application.
7. **NodePort Service:** Exposes the deployed application externally.

### Network Communication

- Jenkins connects to SonarQube through a reverse SSH tunnel.
- Jenkins publishes Docker images to Docker Hub.
- Jenkins pushes updated Kubernetes manifests to GitHub.
- Argo CD monitors the GitHub repository.
- Argo CD communicates with the target K3s Kubernetes API server over TCP port 6443.
- Kubernetes pulls the required Docker image from Docker Hub.
- The application is exposed through NodePort 31899.

---

## Infrastructure Overview

| Infrastructure | Environment | Responsibilities |
|---|---|---|
| CI Server | AWS EC2 | Jenkins, Maven, Docker |
| Code Analysis Server | VMware Ubuntu VM | SonarQube Community Edition |
| GitOps Server | AWS EC2 + K3s | Argo CD |
| Target Server | AWS EC2 + K3s | Spring Boot application |
| Container Registry | Docker Hub | Docker image storage |
| Source and Configuration | GitHub | Application code and Kubernetes manifests |

The Argo CD server and target Kubernetes cluster run on separate EC2 instances and separate K3s environments.

---

## Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Java |
| Application Framework | Spring Boot |
| Build Automation | Apache Maven |
| CI/CD | Jenkins |
| Code Quality | SonarQube |
| Containerization | Docker |
| Container Registry | Docker Hub |
| Container Orchestration | Kubernetes (K3s) |
| GitOps | Argo CD |
| Version Control | Git, GitHub |
| Cloud Platform | AWS EC2 |
| Virtualization | VMware |
| Operating System | Ubuntu Linux |

---

## CI/CD Pipeline Workflow

The Jenkins pipeline automates the Continuous Integration process.

<img width="1324" height="3320" alt="image" src="https://github.com/user-attachments/assets/708f8b43-68d2-444a-aeed-f10bae772c66" />


### Pipeline Stages

**1. Git Checkout**

Jenkins retrieves the application source code from GitHub.

**2. Maven Build**

Maven compiles the Java application and packages it into a JAR file.

```bash
mvn clean package
```

**3. SonarQube Analysis**

Jenkins triggers static code analysis using SonarQube to identify potential bugs, code smells, and code quality issues.

**4. Docker Image Build**

Jenkins builds a Docker image using the application's Dockerfile.

**5. Docker Hub Push**

The generated image is pushed to Docker Hub using Jenkins credentials.

Example:

```text
adminprachi/spring-boot-app:19
```

**6. Kubernetes Manifest Update**

Jenkins updates the Docker image tag in the Kubernetes deployment manifest.

**7. Git Commit and Push**

The modified deployment manifest is committed and pushed to GitHub.

---

## GitOps Deployment Workflow

Argo CD manages the Continuous Deployment process using GitOps principles.

### GitOps Implementation

- Argo CD is configured to monitor the independent GitHub repository.
- The target branch is `main`.
- The application manifest path is `java-maven-sonar-argocd-helm-k8s/spring-boot-app-manifests`.
- Automated synchronization is enabled.
- Self-healing is enabled.
- Argo CD applies the desired configuration to the target K3s cluster.

Jenkins is responsible for updating the Git repository. Argo CD is responsible for synchronizing those changes with Kubernetes.

This keeps GitHub as the source of truth for the Kubernetes deployment configuration.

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

---

## Prerequisites

To reproduce the project, the following tools and services are required:

### Software Requirements

- Java JDK
- Apache Maven
- Git
- Docker
- Jenkins
- SonarQube
- Kubernetes (K3s)
- Argo CD
- kubectl

### Cloud and Repository Requirements

- AWS account with EC2 access.
- GitHub account and repository.
- Docker Hub account.
- Ubuntu environment or VMware virtual machine.
- Required network connectivity between Jenkins, SonarQube, Argo CD, and the target Kubernetes cluster.

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/prachiavhad/Jenkins-CICD-Gitops_project.git
```

Navigate to the project:

```bash
cd Jenkins-CICD-Gitops_project
```

Navigate to the Spring Boot application:

```bash
cd java-maven-sonar-argocd-helm-k8s/spring-boot-app
```

### 2. Verify Java and Maven

```bash
java -version
mvn -version
```

### 3. Build the Spring Boot Application

```bash
mvn clean package
```

The generated JAR file will be available inside the Maven `target` directory.

### 4. Run the Application Locally

```bash
java -jar target/*.jar
```

Access the application:

```text
http://localhost:8080
```

Keep the terminal running while testing the application.

---

## Jenkins Pipeline Configuration

Jenkins is hosted on an AWS EC2 instance and manages the CI pipeline.

### Jenkins Configuration Steps

1. Install Jenkins on the CI EC2 instance.
2. Configure Java and Maven.
3. Install and configure Docker.
4. Ensure the Jenkins user has permission to execute Docker commands.
5. Install the required Jenkins plugins.
6. Configure the GitHub repository.
7. Configure the SonarQube server connection.
8. Add the required credentials in Jenkins.
9. Create a Pipeline job using Pipeline from SCM.
10. Configure the repository URL, branch, and Jenkinsfile path.

### Jenkinsfile Location

```text
java-maven-sonar-argocd-helm-k8s/spring-boot-app/JenkinsFile
```

### Jenkins Credentials

The pipeline uses Jenkins-managed credentials for external integrations.

Examples of credentials configured:

- SonarQube authentication token.
- Docker Hub username and access token.
- GitHub authentication token.

Do not store passwords, tokens, or private keys directly in the Jenkinsfile or GitHub repository.

---

## SonarQube Integration

SonarQube Community Edition runs inside a Docker container on a separate VMware Ubuntu virtual machine.

Jenkins connects to the SonarQube instance using a reverse SSH tunnel.

### SonarQube Container

The SonarQube service runs on port `9000` inside the Ubuntu VM.

Check its status:

```bash
curl http://localhost:9000/api/system/status
```

### SSH Tunnel

The reverse SSH tunnel forwards Jenkins EC2's local port `19000` to SonarQube's port `9000` on the VMware machine.

Example:

```bash
ssh -N -o ExitOnForwardFailure=yes \
-R 19000:127.0.0.1:9000 \
ubuntu@<JENKINS-EC2-PUBLIC-IP>
```

The tunnel must remain active while Jenkins performs SonarQube analysis.

Jenkins accesses SonarQube using:

```text
http://localhost:19000
```

This allows the Jenkins server to communicate with the SonarQube instance running in the separate virtual machine.

---

## Docker Image Management

Jenkins builds and publishes the application image to Docker Hub.

### Example Docker Image

```text
adminprachi/spring-boot-app:19
```

### Build Image Manually

From the Spring Boot application directory:

```bash
docker build -t adminprachi/spring-boot-app:latest .
```

### Verify Image

```bash
docker images
```

### Run Container Locally

```bash
docker run -d \
-p 8080:8080 \
--name spring-boot-app \
adminprachi/spring-boot-app:latest
```

Access:

```text
http://localhost:8080
```

The Jenkins pipeline automates image creation and publishing during normal pipeline execution.

---

## Kubernetes Deployment

The application is deployed on a K3s Kubernetes cluster running on a separate AWS EC2 instance.

### Kubernetes Resources

The project uses:

- Deployment
- Service

The Deployment maintains two application replicas.

### Deployment Manifest

File:

```text
spring-boot-app-manifests/deployment.yml
```

The Deployment defines the container image and replica configuration.

Example:

```yaml
spec:
  replicas: 2
```

### Service Manifest

File:

```text
spring-boot-app-manifests/service.yml
```

The Service exposes the application using NodePort.

The current NodePort is:

```text
31899
```

### Verify Kubernetes Resources

Check the Kubernetes nodes:

```bash
sudo k3s kubectl get nodes
```

Check the application pods:

```bash
sudo k3s kubectl get pods
```

Check the Deployment:

```bash
sudo k3s kubectl get deployments
```

Check the Service:

```bash
sudo k3s kubectl get svc
```

Check the container images:

```bash
sudo k3s kubectl get pods \
-o custom-columns=NAME:.metadata.name,IMAGE:.spec.containers[0].image,STATUS:.status.phase
```

### Expected Deployment

```text
NAME                               READY   STATUS
spring-boot-app-xxxxxxxxxx-xxxxx   1/1     Running
spring-boot-app-xxxxxxxxxx-xxxxx   1/1     Running
```

The actual pod names will differ.

---

## Argo CD Configuration

Argo CD runs on a separate AWS EC2 instance inside its own K3s cluster.

It monitors the GitHub repository and manages deployment synchronization with the target K3s cluster.

### Argo CD Application Configuration

| Configuration | Value |
|---|---|
| Application Name | `spring-boot-app` |
| Repository | `Jenkins-CICD-Gitops_project` |
| Branch | `main` |
| Manifest Path | `java-maven-sonar-argocd-helm-k8s/spring-boot-app-manifests` |
| Destination Namespace | `default` |
| Sync Policy | Automated |
| Self Heal | Enabled |

### Verify Argo CD Application

```bash
argocd app get spring-boot-app
```

Expected status:

```text
Sync Status: Synced
Health Status: Healthy
```

Argo CD automatically detects changes in GitHub and applies the updated manifests to the target Kubernetes cluster.

---

## Accessing the Application

The Spring Boot application is exposed through the Kubernetes NodePort Service.

### Application URL

```text
http://<TARGET-EC2-PUBLIC-IP>:31899
```

Replace `<TARGET-EC2-PUBLIC-IP>` with the current public IPv4 address of the target Kubernetes EC2 instance.

### Network Configuration

Ensure the target EC2 Security Group allows inbound TCP traffic on port `31899` from your permitted client IP.

The Kubernetes API communication between Argo CD and the target cluster uses port `6443`.

The SSH access rules should remain restricted to trusted IP addresses.

---

## Screenshots

Screenshots of the actual implementation will be added to document the pipeline and deployment process.

### 1. Project Architecture

![CI/CD and GitOps Architecture](screenshots/01-architecture.png)

### 2. Jenkins Pipeline

![Jenkins Pipeline](screenshots/02-jenkins-pipeline.png)

### 3. Successful Jenkins Build

![Jenkins Successful Build](screenshots/03-jenkins-success.png)

### 4. SonarQube Dashboard

![SonarQube Dashboard](screenshots/04-sonarqube.png)

### 5. Docker Hub Repository

![Docker Hub Image](screenshots/05-dockerhub.png)

### 6. GitHub Kubernetes Manifest

![GitHub Deployment Manifest](screenshots/06-github-manifest.png)

### 7. Argo CD Application Status

![Argo CD Synced and Healthy](screenshots/07-argocd.png)

### 8. Kubernetes Running Pods

![Kubernetes Pods](screenshots/08-kubernetes-pods.png)

### 9. Live Spring Boot Application

![Live Spring Boot Application](screenshots/09-live-application.png)

---

## Key Implementation Highlights

- Implemented an end-to-end CI/CD pipeline using Jenkins.
- Automated Java application builds and packaging using Maven.
- Integrated SonarQube for static code analysis.
- Automated Docker image creation and publishing to Docker Hub.
- Used Jenkins credentials for secure authentication.
- Automated Kubernetes manifest image-tag updates.
- Implemented GitOps-based deployment using Argo CD.
- Configured automated synchronization and self-healing.
- Deployed the application on a separate K3s Kubernetes cluster.
- Configured two application replicas.
- Exposed the application through a NodePort Service.
- Used separate infrastructure environments for CI, code analysis, GitOps, and application deployment.

---

## Troubleshooting

| Issue | Possible Cause | Solution |
|---|---|---|
| Jenkins build failure | Maven or pipeline configuration issue | Check Jenkins console logs and Maven configuration. |
| SonarQube connection failure | SSH tunnel unavailable | Verify the reverse SSH tunnel and SonarQube status. |
| Docker permission denied | Jenkins user lacks Docker permissions | Verify Docker group permissions. |
| Docker image pull failure | Incorrect image name or tag | Verify the image in Docker Hub and deployment manifest. |
| Kubernetes ImagePullBackOff | Invalid or unavailable container image | Check the image reference and registry access. |
| Argo CD OutOfSync | Git and cluster configurations differ | Refresh the application and inspect synchronization status. |
| Kubernetes pods not running | Application or deployment issue | Inspect pod details and logs. |
| Application not accessible | NodePort or security group configuration | Verify the Service, public IP, and inbound rules. |

Useful Kubernetes troubleshooting commands:

```bash
sudo k3s kubectl describe pod <POD-NAME>
```

```bash
sudo k3s kubectl logs <POD-NAME>
```

```bash
sudo k3s kubectl get events --sort-by=.metadata.creationTimestamp
```

---

## Learning Outcomes

Through this hands-on project, I gained practical experience in:

- Designing and implementing CI/CD pipelines using Jenkins.
- Building Java applications using Maven.
- Integrating SonarQube for static code analysis.
- Containerizing applications using Docker.
- Publishing versioned images to Docker Hub.
- Managing Kubernetes Deployments and Services.
- Implementing GitOps workflows using Argo CD.
- Integrating GitHub with Jenkins and Argo CD.
- Managing separate cloud and virtualized infrastructure environments.
- Configuring SSH tunnels and network connectivity.
- Troubleshooting CI/CD, container, Kubernetes, and deployment issues.

## Acknowledgment

The Spring Boot application and initial project structure were adapted from the **Jenkins Zero to Hero** learning material by [Abhishek Veeramalla](https://github.com/iam-veeramalla).

The CI/CD configuration, infrastructure setup, SonarQube integration, Docker automation, Kubernetes deployment, and GitOps workflow were implemented and customized as part of this hands-on project.

## Author

**Prachi Avhad**

- GitHub: [prachiavhad](https://github.com/prachiavhad)
- LinkedIn: [Connect on LinkedIn](https://www.linkedin.com/)
!
