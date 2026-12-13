# Node.js Application with Docker and GitHub Actions CI/CD

## Project Overview

This project demonstrates the implementation of a basic Node.js application with Docker containerization and automated CI/CD using GitHub Actions.

The application is tested automatically, packaged into a Docker image, and pushed to Docker Hub whenever changes are pushed to the GitHub repository.

## Technologies Used

- **Node.js** – Application runtime.
- **Docker** – Containerization of the application.
- **Docker Hub** – Storage for the built Docker image.
- **Git & GitHub** – Source code management and version control.
- **GitHub Actions** – Automation of the CI/CD pipeline.
- **GitHub Secrets** – Secure storage of Docker Hub credentials.

## Project Structure

```text
nodejs-demo-app/
│
├── .github/
│   └── workflows/
│       └── main.yml
│
├── app.js
├── package.json
├── package-lock.json
├── Dockerfile
├── README.md
├── DOCUMENTATION.md
└── images/
```

## CI/CD Workflow

The project uses GitHub Actions to automate the following process:

1. A developer pushes code changes to the GitHub repository.
2. GitHub Actions automatically triggers the workflow.
3. The application dependencies are installed.
4. Automated tests are executed.
5. If the tests pass, Docker builds the application image.
6. GitHub Actions authenticates with Docker Hub using repository secrets.
7. The Docker image is pushed to Docker Hub with the `latest` tag and a commit-specific tag.

## Pipeline Architecture

```text
       Developer
           |
           v
      Git Push
           |
           v
     GitHub Repository
           |
           v
      GitHub Actions
           |
           v
    Install Dependencies
           |
           v
      Run Tests
           |
           v
      Build Docker Image
           |
           v
     Docker Hub Login
           |
           v
    Push Docker Image
           |
           v
       Docker Hub
```

## Screenshots

### 1. Project Repository

![GitHub Repository](images/01-github-repository.png)

### 2. GitHub Actions Workflow

![GitHub Actions Workflow](images/02-github-actions-workflow.png)

### 3. Successful Build and Test

![Build and Test Success](images/03-build-and-test-success.png)

### 4. Successful Docker Image Build and Push

![Docker Build and Push](images/04-docker-build-push-success.png)

### 5. Docker Hub Image

![Docker Hub Repository](images/05-dockerhub-image.png)

## Security

Docker Hub credentials are stored as GitHub Actions repository secrets instead of being hardcoded in the workflow.

The workflow uses:

- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`

## Outcome

Successfully implemented an automated CI/CD pipeline that tests a Node.js application, builds a Docker image, and publishes the image to Docker Hub through GitHub Actions.

## Further Improvements

- Deploy the Docker image to a cloud platform.
- Add automated application deployment.
- Introduce application monitoring and logging.
- Add more comprehensive automated tests.