# Overview

My docker notes

## Image V/S Container

- _**Image**_
  - A Docker image is a read-only template that contains the application code, runtime, libraries, dependencies, and configuration necessary to run a piece of software.
  - It acts as a blueprint or a static snapshot of an application's environment.
  - Images are built from a Dockerfile, which specifies the instructions for creating the image layer by layer.
  - They are immutable, meaning once an image is created, its contents cannot be changed. Any modifications require rebuilding a new image from an updated Dockerfile.
  - Images are shareable and can be stored in registries like Docker Hub for easy distribution and version control.  
  
- _**Container**_
  - A Docker container is a runtime instance of a Docker image.
  - It is a lightweight, isolated environment where an application runs, utilizing the resources of the host operating system but remaining isolated from other containers and the host system itself.
  - Containers are created from an image using the `docker run` command.
  - Unlike images, containers are modifiable at runtime, with changes stored in a thin, writable layer on top of the immutable image layers.
  - Containers are ephemeral; any changes made to the writable layer are typically lost when the container is stopped or removed, unless explicitly committed to a new image.
  - Multiple containers can be launched from a single image, each running independently with its own isolated environment.

## Docker Hub

- public repository of Images

## Docker commands

- `docker ps` : List containers
- `docker pull` : to pull image from repo
- `docker run` : run docker iamge
- `docker run -d` : run docker iamge in detach mode
- `docker run -p <Localhost  Port>:<applciation port>`: for port forwarding
- `docker exec -it <container name or id> /bin/bash`: to get interactive shell into container

## Debugging Containers

- `docker logs <container name or id>`

## Docker Compose

- Simplified Configuration: Docker Compose uses a single YAML file (typically `compose.yml`) to define all the services, networks, and volumes required for your application. This centralizes the configuration and makes it easy to manage.
- Multi-container Orchestration: It allows you to define and manage multiple interdependent containers as a single unit, ensuring they start in the correct order and can communicate with each other.
- Portability: The `compose.yml` file provides a consistent way to define your application's environment, making it easy to share and reproduce across different development, testing, and production environments.
- Rapid Development: Compose caches configurations, allowing for quick restarts of services that haven't changed, which speeds up the development cycle.
- Single Command Management: With a single command like `docker compose up`, you can build, create, and start all the services defined in your `compose.yml` file. Similarly, `docker compose down` can stop and remove all associated containers, networks, and volumes.

**_Commands:_**

- `docker-compose up -f <compose yaml file>`
- `docker-compose down -f <compose yaml file>`

Compose file example:
docker-compose.yaml

```yaml
version: '3'
services:
  web:
    image: nginx:latest
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/share/nginx/html:ro
    networks:
      - webnet

  app:
    image: python:3.9-slim
    command: python -m http.server 8000
    working_dir: /app
    volumes:
      - ./app:/app
    ports:
      - "8000:8000"
    networks:
      - webnet
```

## Dockerfile Build

- `docker build -t <image>:<tag> .`

_dockerfile:_

```dockerfile
# Dockerfile to create a simple Python HTTP server

# Form image with Python 3.9
FROM python:3.9-slim 

# Run to execute commands in the image
RUN mkdir -p /home/app

# Copy application files to the container: COPY <host> <container>
COPY ./app /home/app

# Set working directory
WORKDIR /home/app

# Entry point to start the server
CMD [ "python3","-m", "http.server", "8000" ]
```
