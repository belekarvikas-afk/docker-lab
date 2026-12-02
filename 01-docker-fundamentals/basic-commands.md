
# 💻 Docker Basic Commands

This file contains commonly used Docker CLI commands.

## 1. Version & Information

```bash
docker --version
docker version
docker info
```

## 2. Working with Images

```bash
docker images
docker pull nginx
docker image ls
docker image inspect nginx
```

## 3. Working with Containers

```bash
docker ps
docker ps -a
docker run hello-world
docker run -it ubuntu bash
docker start <container_id>
docker stop <container_id>
docker restart <container_id>
docker rm <container_id>
```

## 4. Container Logs

```bash
docker logs <container_id>
docker logs -f <container_id>
```

## 5. Execute Commands Inside Containers

```bash
docker exec -it <container_id> bash
```

## 6. Cleanup Commands

```bash
docker container prune
docker image prune
docker system df
```

## 7. Help Commands

```bash
docker --help
docker run --help
docker image --help
docker container --help
```

## Important Notes

- `docker ps` shows running containers.
- `docker ps -a` shows all containers.
- `docker images` lists available images.
- `docker logs` displays container logs.
- `docker exec` runs commands inside a running container.

**Note:** Cleanup commands can delete unused Docker resources. Review before executing them.
