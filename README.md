# My DevOps App

A small Flask web app that I use as a practice project while learning the
DevOps lifecycle end to end: Linux, Git, scripting, containers, CI/CD,
cloud, infrastructure as code, and monitoring.

The app is intentionally simple. The focus is everything around it:
how code is built, tested, shipped, run, and watched.

## Endpoints
- `/` returns a greeting
- `/health` returns `{"status": "ok"}` (used for health checks)

## Run locally
    python3 -m venv venv
    source venv/bin/activate
    pip install -r requirements.txt
    python app.py

## Run tests
    pytest

## Run with Docker
    docker build -t my-devops-app .
    docker run -d -p 5000:5000 --name my-devops-app my-devops-app
    curl http://localhost:5000/health

Stop and remove the container:

    docker stop my-devops-app
    docker rm my-devops-app

## Learning roadmap

| Area | Status |
|---|---|
| DevOps culture and fundamentals | Done |
| Linux and the command line | In progress |
| Networking basics | Done |
| Git and GitHub | Done |
| Bash scripting | Done |
| Docker | Done |
| Cloud computing (AWS) | Planned |
| Infrastructure as Code (Terraform) | Planned |
| Terraform real-world scenarios | Planned |
| CI/CD with GitHub Actions | Planned |
| Advanced CI/CD and deployment strategies | Planned |
| Kubernetes fundamentals | Planned |
| Kubernetes production readiness and Helm | Planned |
| Monitoring and logging | Planned |
| CI/CD for Kubernetes and final project | Planned |

I update this table as I complete each stage.

