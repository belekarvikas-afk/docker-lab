
# 🐳 Introduction to Docker

## 1. What is Docker?

Docker is an open-source platform that allows developers to build, package, and run applications inside lightweight, portable containers.

Containers include everything required to run an application, such as:
- Application code
- Dependencies
- Libraries
- Configuration files

## 2. Why Docker?

Docker solves the common problem:

"It works on my machine, but not on another machine."

Benefits:
- Portability
- Consistency
- Lightweight environment
- Faster deployment
- Scalability
- Isolation

## 3. What is Containerization?

Containerization is the process of packaging an application and its dependencies into a container.

It allows applications to run consistently across different environments.

## 4. Docker vs Virtual Machines

| Docker Containers | Virtual Machines |
|---|---|
| Lightweight | More resource-intensive |
| Share host OS kernel | Run their own guest OS |
| Start quickly | Usually start slower |
| Container-level isolation | Hardware-level virtualization |

## 5. Docker Architecture

Docker mainly consists of:

- Docker Client
- Docker Daemon
- Docker Images
- Docker Containers
- Docker Registries

## 6. Important Docker Components

### Docker Client
The interface used to communicate with Docker.

### Docker Daemon
The background service responsible for managing Docker objects.

### Docker Image
A read-only template used to create containers.

### Docker Container
A runnable instance of an image.

### Docker Registry
A place where Docker images are stored and distributed.

## 7. First Docker Command

```bash
docker --version
```

Check Docker information:

```bash
docker info
```

Run your first container:

```bash
docker run hello-world
```

## 8. Learning Notes

- Docker is a containerization platform.
- Images are used to create containers.
- Containers provide isolated application environments.
- Docker helps maintain consistency across environments.

## References

- https://docs.docker.com/get-started/
- https://docs.docker.com/engine/
