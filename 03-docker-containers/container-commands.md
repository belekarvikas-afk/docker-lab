
# 🚀 Docker Container Commands

## 1. What is a Container?

A container is a runnable instance of a Docker image.

Containers provide isolated environments for applications.

## 2. Create and Run Containers

```bash
docker run hello-world
docker run nginx
docker run -d nginx
```

## 3. Port Mapping

```bash
docker run -d -p 8080:80 nginx
```

Format:

```text
HOST_PORT:CONTAINER_PORT
```

## 4. Container Listing

```bash
docker ps
docker ps -a
```

## 5. Start, Stop and Restart

```bash
docker start <container_id>
docker stop <container_id>
docker restart <container_id>
```

## 6. Container Logs

```bash
docker logs <container_id>
docker logs -f <container_id>
```

## 7. Access Running Containers

```bash
docker exec -it <container_id> sh
```

## 8. Container Inspection

```bash
docker inspect <container_id>
docker stats
docker top <container_id>
```

## 9. Remove Containers

```bash
docker rm <container_id>
docker rm -f <container_id>
```

## 10. Environment Variables

```bash
docker run -d \
  -e APP_ENV=development \
  nginx
```

## 11. Named Containers

```bash
docker run -d --name my-nginx nginx
```

## Learning Notes

- Containers can be started and stopped.
- Containers can expose application ports.
- Logs help with troubleshooting.
- Environment variables configure applications.
