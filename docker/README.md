# Docker Patterns

## Purpose
Local containerization patterns for Hub prototypes.
Spin up a local Docker container to verify code works in an isolated environment
before deploying to GCP.

## Why Docker
- Ensures code runs the same way everywhere
- Isolates dependencies from local machine
- Mirrors production environment locally
- Catches environment specific bugs before deployment

## Basic Dockerfile Template
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

CMD ["python", "main.py"]

## Basic Docker Commands
Build the container:
docker build -t your-app-name .

Run the container:
docker run -it --rm your-app-name

Run with port mapping:
docker run -it --rm -p 8080:8080 your-app-name

Stop the container:
docker stop your-app-name

List running containers:
docker ps

List all containers:
docker ps -a

Remove a container:
docker rm your-app-name

## Workflow
1. Write and test code locally first
2. Create Dockerfile in project root
3. Build container — docker build
4. Run container — docker run
5. Verify everything works inside container
6. Push to GCP if all good

## Status
Template ready — Dockerfiles added per prototype as needed