# Flask, PostgreSQL and CI

A small example that runs a Flask app with PostgreSQL behind Nginx, and builds its Docker image with GitHub Actions.

## Features
- One page that reports whether the database connection works
- Three services with Docker Compose: app, database and proxy
- GitHub Actions builds the image, checks that the server responds and pushes it to Docker Hub

## Tech stack
- Python, Flask, psycopg2
- PostgreSQL 16, Nginx
- Docker, Docker Compose, GitHub Actions

## How to run
You need Docker.

```bash
docker compose up --build
```
Open http://localhost.

The database password in `docker-compose.yml` and `app.py` is for local use only.

## CI setup
The workflow is in `.github/workflows/ci.yml`. To push images, add the repository secrets `DOCKER_USERNAME` and `DOCKER_PASSWORD`.
