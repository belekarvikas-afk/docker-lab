
# 🟢 Project 02 — Node.js Application with Docker

## Project Overview

In this project, we will create a simple Node.js application and run it inside a Docker container.

## Objectives

- Create a Node.js application.
- Understand Dockerfile instructions.
- Build a custom Docker image.
- Run a Node.js application inside Docker.
- Access the application using port mapping.

## Prerequisites

- Docker installed
- Basic JavaScript knowledge
- Basic Node.js knowledge

## Project Structure

```text
02-nodejs-docker/
│
├── README.md
├── app.js
├── package.json
└── Dockerfile
```

## Step 1: Create package.json

```json
{
  "name": "docker-node-app",
  "version": "1.0.0",
  "description": "Node.js Docker Practice",
  "main": "app.js",
  "scripts": {
    "start": "node app.js"
  }
}
```

## Step 2: Create app.js

```javascript
const http = require("http");

const server = http.createServer((req, res) => {
    res.writeHead(200, {
        "Content-Type": "text/html"
    });

    res.end("<h1>Hello from Node.js Docker Container!</h1>");
});

server.listen(3000, "0.0.0.0", () => {
    console.log("Server running on port 3000");
});
```

## Step 3: Create Dockerfile

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package.json ./

COPY app.js ./

EXPOSE 3000

CMD ["npm", "start"]
```

## Step 4: Build Docker Image

```bash
docker build -t node-docker-app .
```

## Step 5: Run Container

```bash
docker run -d \
  --name node-app \
  -p 3000:3000 \
  node-docker-app
```

## Step 6: Verify Application

Open:

http://localhost:3000

Expected output:

Hello from Node.js Docker Container!

## Step 7: Check Logs

```bash
docker logs node-app
```

## Step 8: Cleanup

```bash
docker stop node-app
docker rm node-app
```

## What I Learned

- Node.js application containerization
- Dockerfile creation
- Docker image building
- Port mapping
- Running applications inside containers
