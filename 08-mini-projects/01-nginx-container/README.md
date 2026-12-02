
# 🌐 Project 01 — Nginx Container

## Project Overview

In this project, we will run an Nginx web server inside a Docker container.

We will also configure port mapping and serve a custom HTML page.

## Objectives

- Understand how Docker containers work.
- Run an Nginx container.
- Configure port mapping.
- Serve a custom HTML page.
- Access the application through a browser.

## Prerequisites

- Docker installed
- Basic Linux commands
- Terminal access

## Step 1: Pull Nginx Image

```bash
docker pull nginx
```

## Step 2: Run Nginx Container

```bash
docker run -d \
  --name my-nginx \
  -p 8080:80 \
  nginx
```

## Step 3: Verify Container

```bash
docker ps
```

## Step 4: Access Application

Open your browser:

http://localhost:8080

You should see the default Nginx welcome page.

## Step 5: Create Custom HTML Page

Create a file named `index.html`.

```html
<!DOCTYPE html>
<html>
<head>
    <title>Docker Lab</title>
</head>
<body>
    <h1>Welcome to Docker Lab!</h1>
    <p>My first Nginx container is running.</p>
</body>
</html>
```

## Step 6: Run Nginx with Custom HTML

Stop and remove the previous container:

```bash
docker rm -f my-nginx
```

Run Nginx with the custom HTML file:

```bash
docker run -d \
  --name my-nginx \
  -p 8080:80 \
  -v "$(pwd)/index.html:/usr/share/nginx/html/index.html:ro" \
  nginx
```

Open:

http://localhost:8080

## Step 7: Useful Commands

```bash
docker ps
docker logs my-nginx
docker stop my-nginx
docker start my-nginx
docker rm -f my-nginx
```

## Expected Result

A custom HTML webpage should be accessible through the Nginx container.

## What I Learned

- Running Docker containers
- Pulling Docker images
- Port mapping
- Bind mounts
- Container management
