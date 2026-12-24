# DevSecOps Pipeline

A Flask application demonstrating a secure CI/CD pipeline using Docker and GitHub Actions.

## Features

- Flask application with home and health endpoints
- Automated testing using pytest
- Docker containerization
- Non-root container execution
- Gunicorn production server
- GitHub Actions CI/CD
- Bandit code security scanning
- pip-audit dependency scanning
- Gitleaks secret detection
- Trivy Docker image scanning

## Run locally

Install dependencies:

    python3 -m pip install -r requirements.txt

Run tests:

    python3 -m pytest -v

Start application:

    python3 app.py

## Docker

Build:

    docker build -t devsecops-pipeline:v1 .

Run:

    docker run -p 5001:5000 devsecops-pipeline:v1

## Health endpoint

    GET /health
