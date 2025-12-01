# Docker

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

- public repository for containers

## Docker commands

- `docker ps` : List containers
- `docker pull` : to pull image from repo
- `docker run` : run docker iamge
- `docker run -d` : run docker iamge in detach mode
- `docker run -p <Localhost  Port>:<applciation port>`: for port forwarding
