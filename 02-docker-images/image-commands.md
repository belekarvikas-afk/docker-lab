
# 📦 Docker Image Commands

## 1. What is a Docker Image?

A Docker image is a read-only template used to create Docker containers.

It contains:
- Application code
- Dependencies
- Libraries
- Runtime
- Configuration

## 2. Download Images

```bash
docker pull nginx
docker pull ubuntu
docker pull python
```

## 3. List Images

```bash
docker images
docker image ls
```

## 4. Inspect Images

```bash
docker image inspect nginx
docker history nginx
```

## 5. Build Custom Images

```bash
docker build -t my-image .
```

## 6. Tag Images

```bash
docker tag my-image my-image:v1
```

## 7. Remove Images

```bash
docker rmi my-image
docker image prune
```

## 8. Dockerfile Example

```dockerfile
FROM nginx:alpine

LABEL maintainer="docker-lab"

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

## 9. Build Image from Dockerfile

```bash
docker build -t my-nginx:v1 .
```

## 10. Run Container from Image

```bash
docker run -d -p 8080:80 my-nginx:v1
```

Open in browser:

http://localhost:8080

## Learning Notes

- Images are templates.
- Containers are created from images.
- Dockerfiles define image-building instructions.
- Image tags help manage versions.
