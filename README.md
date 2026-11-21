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

## Learning roadmap

| Area | Status |
|---|---|
| Linux and the command line | In progress |
| Git and GitHub | Done |
| Bash scripting | Planned |
| Docker | Planned |
| CI/CD with GitHub Actions | Planned |
| Networking basics | Planned |
| Cloud (AWS) | Planned |
| Infrastructure as Code (Terraform) | Planned |
| Kubernetes | Planned |
| Monitoring and logging | Planned |

I update this table as I complete each stage.
