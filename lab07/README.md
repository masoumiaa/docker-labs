# Lab 07: Multi-stage Builds and Optimization

## Objectives
- Understand multi-stage builds
- Reduce image size significantly
- Separate build and runtime dependencies
- Optimize image layers
- Implement security best practices
- Create production-ready images

## Introduction

Multi-stage builds allow you to use multiple FROM statements in a Dockerfile. This helps create smaller, more secure production images by separating build-time dependencies from runtime dependencies.

## Exercises

### Exercise 1: The Problem - Large Images

Create a simple Go application:

```bash
mkdir go-app
cd go-app
```

Create `main.go`:

```go
package main

import (
    "fmt"
    "net/http"
)

func handler(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintf(w, "Hello from Go!")
}

func main() {
    http.HandleFunc("/", handler)
    fmt.Println("Server starting on port 8080...")
    http.ListenAndServe(":8080", nil)
}
```

Create `Dockerfile.single` (single-stage):

```dockerfile
FROM golang:1.21

WORKDIR /app
COPY main.go .
RUN go build -o server main.go

EXPOSE 8080
CMD ["./server"]
```

Build and check size:

```bash
docker build -f Dockerfile.single -t go-app-single .
docker images go-app-single
```

**Problem**: Image is ~800MB+ because it includes the entire Go SDK!

### Exercise 2: Multi-stage Build Solution

Create `Dockerfile.multi`:

```dockerfile
# Stage 1: Build
FROM golang:1.21 AS builder

WORKDIR /app
COPY main.go .
RUN go build -o server main.go

# Stage 2: Runtime
FROM alpine:latest

WORKDIR /app
COPY --from=builder /app/server .

EXPOSE 8080
CMD ["./server"]
```

Build and compare:

```bash
docker build -f Dockerfile.multi -t go-app-multi .
docker images | grep go-app
```

**Result**: Multi-stage image is ~10-15MB (50x smaller)!

### Exercise 3: Node.js Multi-stage Build

Create a Node.js project:

```bash
mkdir node-multi
cd node-multi
```

Create `app.js`:

```javascript
const express = require('express');
const app = express();

app.get('/', (req, res) => {
  res.send('Hello from optimized Node.js app!');
});

app.listen(3000, () => {
  console.log('Server running on port 3000');
});
```

Create `package.json`:

```json
{
  "name": "node-multi",
  "version": "1.0.0",
  "main": "app.js",
  "dependencies": {
    "express": "^4.18.2"
  }
}
```

Create `Dockerfile`:

```dockerfile
# Stage 1: Dependencies
FROM node:18-alpine AS dependencies

WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

# Stage 2: Runtime
FROM node:18-alpine

WORKDIR /app
COPY --from=dependencies /app/node_modules ./node_modules
COPY app.js .

EXPOSE 3000
CMD ["node", "app.js"]
```

Build and run:

```bash
docker build -t node-multi .
docker run -d -p 3000:3000 node-multi
```

### Exercise 4: Python Multi-stage Build

Create a Python project:

```bash
mkdir python-multi
cd python-multi
```

Create `app.py`:

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello():
    return 'Hello from optimized Python app!'

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

Create `requirements.txt`:

```
flask==3.0.0
```

Create `Dockerfile`:

```dockerfile
# Stage 1: Builder
FROM python:3.11-slim AS builder

WORKDIR /app
COPY requirements.txt .
RUN pip install --user --no-cache-dir -r requirements.txt

# Stage 2: Runtime
FROM python:3.11-alpine

WORKDIR /app
COPY --from=builder /root/.local /root/.local
COPY app.py .

ENV PATH=/root/.local/bin:$PATH

EXPOSE 5000
CMD ["python", "app.py"]
```

Build:

```bash
docker build -t python-multi .
```

### Exercise 5: Multiple Build Stages

Create `Dockerfile` with multiple build stages:

```dockerfile
# Stage 1: Download dependencies
FROM alpine:latest AS downloader
RUN apk add --no-cache curl
RUN curl -o /tmp/file.txt https://raw.githubusercontent.com/docker-library/hello-world/master/README.md

# Stage 2: Process data
FROM alpine:latest AS processor
COPY --from=downloader /tmp/file.txt .
RUN wc -l file.txt > /tmp/count.txt

# Stage 3: Final image
FROM alpine:latest
COPY --from=processor /tmp/count.txt .
CMD cat count.txt
```

### Exercise 6: Named Stages and Selective Copying

```dockerfile
# Build stage
FROM node:18 AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# Test stage
FROM build AS test
RUN npm test

# Production stage
FROM nginx:alpine AS production
COPY --from=build /app/dist /usr/share/nginx/html
```

Build specific stage:

```bash
# Build only up to test stage
docker build --target test -t myapp-test .

# Build production stage
docker build --target production -t myapp-prod .
```

### Exercise 7: Optimizing Layer Caching

**Bad practice** (breaks cache often):

```dockerfile
FROM node:18
WORKDIR /app
COPY . .
RUN npm install
```

**Good practice** (cache-friendly):

```dockerfile
FROM node:18
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
```

### Exercise 8: Security - Non-root User

Create `Dockerfile`:

```dockerfile
FROM python:3.11-alpine

# Create non-root user
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

# Change ownership
RUN chown -R appuser:appgroup /app

# Switch to non-root user
USER appuser

EXPOSE 5000
CMD ["python", "app.py"]
```

### Exercise 9: Using Build Cache Mounts (BuildKit)

Enable BuildKit and use cache mounts:

```dockerfile
# syntax=docker/dockerfile:1

FROM golang:1.21 AS builder

WORKDIR /app
COPY go.* ./
RUN --mount=type=cache,target=/go/pkg/mod \
    go mod download

COPY . .
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    go build -o server .

FROM alpine:latest
COPY --from=builder /app/server .
CMD ["./server"]
```

Build with BuildKit:

```bash
# Enable BuildKit
$env:DOCKER_BUILDKIT=1  # PowerShell
docker build -t optimized-go .
```

### Exercise 10: Production-Ready Dockerfile Template

```dockerfile
# syntax=docker/dockerfile:1

# Build stage
FROM node:18-alpine AS builder

WORKDIR /app

# Copy dependency files
COPY package*.json ./

# Install dependencies with cache mount
RUN --mount=type=cache,target=/root/.npm \
    npm ci --only=production

# Copy source code
COPY . .

# Build application
RUN npm run build

# Production stage
FROM node:18-alpine

# Set environment
ENV NODE_ENV=production

# Create non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

WORKDIR /app

# Copy built application
COPY --from=builder --chown=nodejs:nodejs /app/dist ./dist
COPY --from=builder --chown=nodejs:nodejs /app/node_modules ./node_modules

# Switch to non-root user
USER nodejs

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD node healthcheck.js

EXPOSE 3000

CMD ["node", "dist/server.js"]
```

## Challenge

Create an optimized multi-stage build for a full-stack application:

1. **Frontend**: React/Vue/Angular application
   - Build stage with Node.js
   - Production stage with Nginx
   - Serve static files

2. **Backend**: API (any language)
   - Build stage for compilation/dependencies
   - Minimal runtime stage
   - Non-root user
   - Health check

3. Requirements:
   - Image size under 50MB for backend
   - Image size under 30MB for frontend
   - Use named stages
   - Implement layer caching
   - Add health checks
   - Run as non-root
   - Add labels and metadata

## Best Practices Summary

1. **Use multi-stage builds** - Separate build from runtime
2. **Choose minimal base images** - Alpine, distroless
3. **Order instructions by change frequency** - Cache optimization
4. **Use specific versions** - Reproducible builds
5. **Run as non-root** - Security
6. **Use .dockerignore** - Smaller build context
7. **Combine RUN commands** - Fewer layers
8. **Clean up in same layer** - Smaller images
9. **Use build cache mounts** - Faster builds
10. **Add health checks** - Better orchestration

## Key Takeaways

- Multi-stage builds dramatically reduce image size
- Each FROM starts a new build stage
- Use `COPY --from=stage` to copy between stages
- Name stages with `AS stagename`
- Build specific stages with `--target`
- Final stage determines final image size
- Only the last stage matters for final image
- Build dependencies can be isolated
- Significantly improves security by reducing attack surface
- Essential for production deployments

## Cleanup

```bash
# Stop and remove containers
docker stop $(docker ps -aq)
docker rm $(docker ps -aq)

# Remove images
docker rmi go-app-single go-app-multi node-multi python-multi

# Clean build cache
docker builder prune -a
```

## Next Steps

Proceed to [Lab 08](../lab08/README.md) to learn about Docker Compose!
