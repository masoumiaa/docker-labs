# Lab 06: Building Custom Images with Dockerfile

## Objectives
- Understand Dockerfile syntax and instructions
- Build custom Docker images
- Use build context effectively
- Manage image layers
- Follow Dockerfile best practices
- Tag and version images

## Introduction

A Dockerfile is a text file containing instructions to build a Docker image. Each instruction creates a new layer in the image.

## Exercises

### Exercise 1: Your First Dockerfile

Create a simple Dockerfile:

```bash
# Create a project directory
mkdir my-first-image
cd my-first-image
```

Create a file named `Dockerfile`:

```dockerfile
FROM alpine:latest
RUN echo "Hello Docker!" > /hello.txt
CMD cat /hello.txt
```

Build the image:

```bash
docker build -t my-first-image .
```

Run a container:

```bash
docker run my-first-image
```

### Exercise 2: Understanding Dockerfile Instructions

Create `Dockerfile`:

```dockerfile
# Base image
FROM ubuntu:22.04

# Metadata
LABEL maintainer="student@example.com"
LABEL version="1.0"
LABEL description="Learning Dockerfile instructions"

# Install packages (creates a layer)
RUN apt-get update && \
    apt-get install -y curl wget && \
    rm -rf /var/lib/apt/lists/*

# Set environment variables
ENV APP_HOME=/app
ENV APP_VERSION=1.0

# Set working directory
WORKDIR $APP_HOME

# Copy files from host to image
COPY . .

# Expose port (documentation only)
EXPOSE 8080

# Default command
CMD ["echo", "Container started!"]
```

Build:
```bash
docker build -t dockerfile-demo .
```

### Exercise 3: Build a Python Web Application

Create project structure:

```bash
mkdir python-webapp
cd python-webapp
```

Create `app.py`:

```python
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello():
    return '<h1>Hello from Docker!</h1>'

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

Create `requirements.txt`:

```
flask==3.0.0
```

Create `Dockerfile`:

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 5000

CMD ["python", "app.py"]
```

Build and run:

```bash
docker build -t python-webapp .
docker run -d -p 5000:5000 --name webapp python-webapp
```

Test: http://localhost:5000

### Exercise 4: Build a Node.js Application

Create project structure:

```bash
mkdir node-webapp
cd node-webapp
```

Create `server.js`:

```javascript
const http = require('http');
const port = 3000;

const server = http.createServer((req, res) => {
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/html');
  res.end('<h1>Hello from Node.js in Docker!</h1>');
});

server.listen(port, '0.0.0.0', () => {
  console.log(`Server running on port ${port}`);
});
```

Create `package.json`:

```json
{
  "name": "node-webapp",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  }
}
```

Create `Dockerfile`:

```dockerfile
FROM node:18-alpine

WORKDIR /usr/src/app

COPY package*.json ./
RUN npm install

COPY server.js .

EXPOSE 3000

CMD ["npm", "start"]
```

Build and run:

```bash
docker build -t node-webapp .
docker run -d -p 3000:3000 --name nodeapp node-webapp
```

### Exercise 5: Using .dockerignore

Create `.dockerignore` file:

```
node_modules
npm-debug.log
.git
.gitignore
.dockerignore
*.md
.env
```

This prevents unnecessary files from being copied into the image.

### Exercise 6: Multi-Layer Optimization

**Bad practice** (creates many layers):

```dockerfile
FROM alpine
RUN apk add --no-cache python3
RUN apk add --no-cache py3-pip
RUN apk add --no-cache git
```

**Good practice** (single layer):

```dockerfile
FROM alpine
RUN apk add --no-cache \
    python3 \
    py3-pip \
    git
```

### Exercise 7: Build Arguments (ARG)

Create `Dockerfile`:

```dockerfile
FROM ubuntu:22.04

ARG DEBIAN_FRONTEND=noninteractive
ARG VERSION=1.0

LABEL version=$VERSION

RUN apt-get update && \
    apt-get install -y python3 && \
    rm -rf /var/lib/apt/lists/*

CMD ["python3", "--version"]
```

Build with arguments:

```bash
docker build --build-arg VERSION=2.0 -t argtest .
```

### Exercise 8: ENTRYPOINT vs CMD

**CMD** - Can be overridden:

```dockerfile
FROM alpine
CMD ["echo", "default message"]
```

```bash
docker build -t cmd-test .
docker run cmd-test                    # Outputs: default message
docker run cmd-test echo "custom"      # Outputs: custom
```

**ENTRYPOINT** - Always executes:

```dockerfile
FROM alpine
ENTRYPOINT ["echo"]
CMD ["default message"]
```

```bash
docker build -t entry-test .
docker run entry-test                  # Outputs: default message
docker run entry-test "custom"         # Outputs: custom
```

### Exercise 9: Build History and Layers

```bash
# View image layers
docker history python-webapp

# See detailed layer information
docker inspect python-webapp
```

### Exercise 10: Image Tagging and Versioning

```bash
# Build with multiple tags
docker build -t myapp:1.0 -t myapp:latest .

# Tag an existing image
docker tag myapp:1.0 myapp:1.0.1
docker tag myapp:1.0 myapp:production

# List all versions
docker images myapp
```

## Challenge

Build a complete web application image:

1. Choose your language (Python, Node.js, or Go)

2. Create a simple REST API with at least 2 endpoints

3. Create an optimized Dockerfile that:
   - Uses an appropriate base image
   - Sets proper working directory
   - Copies only necessary files
   - Installs dependencies efficiently
   - Sets environment variables
   - Exposes the correct port
   - Has appropriate labels

4. Create a `.dockerignore` file

5. Build the image with proper tags (version + latest)

6. Run and test the container

7. Check the image size and layer count

8. Document your Dockerfile with comments

## Best Practices

1. **Use specific base image versions** - Don't rely on `latest`
2. **Minimize layers** - Combine RUN commands
3. **Order matters** - Put frequently changing instructions last
4. **Use .dockerignore** - Reduce build context
5. **Don't run as root** - Create a user for security
6. **Use COPY over ADD** - Unless you need ADD's features
7. **Clean up in the same layer** - Remove temp files
8. **Use multi-stage builds** - For smaller images (next lab!)
9. **Label your images** - Add metadata
10. **Pin versions** - For reproducibility

## Key Takeaways

- Dockerfile is a recipe for building images
- Each instruction creates a new layer
- Order of instructions matters for caching
- `FROM` specifies the base image
- `RUN` executes commands during build
- `COPY` adds files from build context
- `WORKDIR` sets the working directory
- `EXPOSE` documents ports (doesn't publish)
- `CMD` provides default command (can be overridden)
- `ENTRYPOINT` sets fixed command
- Use `.dockerignore` to exclude files
- Build arguments customize builds

## Cleanup

```bash
# Stop and remove containers
docker stop $(docker ps -aq)
docker rm $(docker ps -aq)

# Remove images
docker rmi my-first-image dockerfile-demo python-webapp node-webapp

# Clean build cache
docker builder prune
```

## Next Steps

Proceed to [Lab 07](../lab07/README.md) to learn about multi-stage builds and optimization!
