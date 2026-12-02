
# 🐍 Project 03 — Python Application with Docker

## Project Overview

In this project, we will create a simple Python Flask application and containerize it using Docker.

## Objectives

- Create a Python application.
- Understand Python dependencies.
- Create a requirements.txt file.
- Write a Dockerfile.
- Build and run a Python Docker image.

## Prerequisites

- Docker installed
- Basic Python knowledge
- Basic terminal knowledge

## Project Structure

```text
03-python-docker/
│
├── README.md
├── app.py
├── requirements.txt
└── Dockerfile
```

## Step 1: Create app.py

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return "<h1>Hello from Python Docker Container!</h1>"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

## Step 2: Create requirements.txt

```text
Flask
```

## Step 3: Create Dockerfile

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 5000

CMD ["python", "app.py"]
```

## Step 4: Build Docker Image

```bash
docker build -t python-docker-app .
```

## Step 5: Run Container

```bash
docker run -d \
  --name python-app \
  -p 5000:5000 \
  python-docker-app
```

## Step 6: Access Application

Open:

http://localhost:5000

Expected output:

Hello from Python Docker Container!

## Step 7: View Logs

```bash
docker logs python-app
```

## Step 8: Cleanup

```bash
docker stop python-app
docker rm python-app
```

## What I Learned

- Python application containerization
- Flask application setup
- Dependency management
- Dockerfile instructions
- Building and running Docker images
