# Project Documentation
## Node.js Application Containerization and CI/CD Automation

## 1. Introduction

The objective of this project is to understand and implement the fundamentals of containerization and Continuous Integration and Continuous Deployment (CI/CD).

A Node.js application is used to demonstrate how application code can be tested, packaged into a Docker image, and published automatically using GitHub Actions.

The implementation reduces the need for manually building and publishing Docker images whenever application code changes.

## 2. Project Objectives

- Develop and run a basic Node.js application.
- Understand Docker and application containerization.
- Create a Dockerfile to package the application.
- Use GitHub for source code management.
- Implement an automated CI/CD pipeline using GitHub Actions.
- Execute application tests automatically.
- Build and publish Docker images to Docker Hub.
- Store credentials securely using GitHub Actions secrets.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| Node.js | Runs the application |
| Docker | Packages the application into a container image |
| Docker Hub | Stores and distributes Docker images |
| Git | Tracks source code changes |
| GitHub | Hosts the source code repository |
| GitHub Actions | Automates CI/CD workflows |
| YAML | Defines the GitHub Actions workflow |
| GitHub Secrets | Securely stores Docker Hub credentials |

## 4. Application Development

A basic Node.js application was created using the following project files:

- `app.js` – Contains the application code.
- `package.json` – Defines project metadata and application scripts.
- `package-lock.json` – Records the dependency tree for consistent installations.

The application can be started using the npm start script.

Automated tests are executed using the Node.js test runner.

## 5. Docker Containerization

### What is Docker?

Docker is a containerization platform that packages an application and its required runtime environment into a portable image.

This allows applications to run consistently across different environments.

### Dockerfile

A Dockerfile defines the instructions required to build the application image.

The project uses a Dockerfile based on the Node.js Alpine image.

Its main instructions include:

- `FROM` – Specifies the base Node.js image.
- `WORKDIR` – Sets the working directory inside the container.
- `COPY` – Copies application files into the image.
- `EXPOSE` – Documents the application port.
- `CMD` – Specifies the command used to start the application.

The resulting Docker image can be used to create and run application containers.

## 6. CI/CD Implementation Using GitHub Actions

### What is CI/CD?

**Continuous Integration (CI)** is the practice of automatically integrating and testing code changes.

**Continuous Delivery/Deployment (CD)** automates the process of preparing or releasing application builds.

GitHub Actions was used to implement the automation pipeline.

### Workflow Configuration

The workflow is defined in:

`.github/workflows/main.yml`

The workflow is triggered when code is pushed to the configured branch.

It contains two main jobs.

### Job 1: Build and Test Application

This job performs the following operations:

1. Checks out the repository code.
2. Sets up the Node.js environment.
3. Installs project dependencies.
4. Executes the application tests.

If the tests fail, the subsequent Docker image publishing job does not proceed.

### Job 2: Build and Push Docker Image

This job runs after the application build and test job succeeds.

Its operations include:

1. Setting up Docker Buildx.
2. Authenticating with Docker Hub.
3. Building the Docker image using the Dockerfile.
4. Tagging the image as `latest`.
5. Creating an additional tag using the Git commit SHA.
6. Pushing both image tags to Docker Hub.

This ensures that the published image can be identified using either the latest tag or its specific source-code commit.

## 7. Secure Credential Management

Docker Hub authentication credentials are stored in GitHub repository secrets.

The following secrets are configured:

| Secret | Purpose |
|---|---|
| `DOCKERHUB_USERNAME` | Docker Hub account username |
| `DOCKERHUB_TOKEN` | Docker Hub access token |

These credentials are referenced by the workflow during authentication.

This avoids storing sensitive credentials directly in the source code or workflow configuration.

## 8. CI/CD Execution Flow

The complete pipeline follows this sequence:

1. Developer makes changes to the application.
2. Changes are committed and pushed to GitHub.
3. GitHub Actions detects the push event.
4. The application build and test job starts.
5. Dependencies are installed and tests are executed.
6. After successful testing, the Docker image job starts.
7. Docker builds the application image.
8. GitHub Actions authenticates with Docker Hub.
9. The image is pushed to Docker Hub.
10. The workflow reports its execution status.

## 9. Implementation Results

The implemented pipeline successfully completed both jobs:

- Build and Test Application – Successful.
- Build and Push Docker Image – Successful.

The Docker image was successfully published to Docker Hub.

### Evidence

![GitHub Actions Successful Workflow](images/06-successful-workflow.png)

![Docker Hub Published Image](images/05-dockerhub-image.png)

## 10. Conclusion

This project provided practical experience with Node.js application development, Docker containerization, GitHub version control, and CI/CD automation.

By integrating GitHub Actions with Docker Hub, the application testing, image building, and image publishing processes were automated.

The project demonstrates the basic principles of DevOps automation and provides a foundation for exploring more advanced CI/CD pipelines and cloud-based application deployment.