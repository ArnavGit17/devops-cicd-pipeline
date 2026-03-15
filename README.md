# DevOps CI/CD Pipeline 🚀

This project demonstrates a simple **End-to-End CI/CD pipeline** using Docker and GitHub Actions.

## Tech Stack

- Node.js
- Docker
- GitHub Actions

## Project Architecture

Developer pushes code → GitHub repository  
↓  
GitHub Actions CI pipeline triggers  
↓  
Docker image builds automatically  
↓  
Container runs the application

## Project Structure

```
devops-cicd-pipeline
│
├── app.js
├── package.json
├── Dockerfile
├── .dockerignore
├── README.md
└── .github/workflows/ci.yml
```

## Run Locally

Clone the repository:

```
git clone https://github.com/YOURUSERNAME/devops-cicd-pipeline.git
cd devops-cicd-pipeline
```

Build Docker image:

```
docker build -t cicd-app .
```

Run container:

```
docker run -p 3000:3000 cicd-app
```

Open browser:

```
http://localhost:3000
```

## CI/CD Pipeline

This repository uses GitHub Actions for CI.

Workflow:

Push Code → GitHub → CI Pipeline → Docker Build

## Future Improvements

- Deploy to AWS EC2
- Kubernetes deployment
- Monitoring with Prometheus & Grafana

## Author

Arnav Tripathi  
Aspiring DevOps Engineer