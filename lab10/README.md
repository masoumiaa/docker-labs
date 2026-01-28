# Lab 10: Container Logs and Debugging

## Objectives
- View and analyze container logs
- Debug running containers
- Troubleshoot common Docker issues
- Use debugging tools and techniques
- Monitor container health
- Inspect container internals

## Introduction

Debugging containerized applications requires different techniques than traditional applications. This lab covers essential tools and strategies for troubleshooting Docker containers.

## Exercises

### Exercise 1: Basic Log Commands

```bash
# Run a container that generates logs
docker run -d --name log-demo nginx

# View logs
docker logs log-demo

# Follow logs in real-time
docker logs -f log-demo

# View last 10 lines
docker logs --tail 10 log-demo

# View logs with timestamps
docker logs -t log-demo

# View logs since specific time
docker logs --since 5m log-demo
docker logs --since 2024-01-01 log-demo
```

### Exercise 2: Application Logging

Create a Python app that logs:

```bash
mkdir logging-app
cd logging-app
```

Create `app.py`:

```python
import logging
import time
from datetime import datetime

# Configure logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)

logger = logging.getLogger(__name__)

def main():
    logger.info("Application started")
    
    counter = 0
    while True:
        counter += 1
        
        if counter % 5 == 0:
            logger.warning(f"Warning: Counter reached {counter}")
        
        if counter % 10 == 0:
            logger.error(f"Error: Counter reached {counter}")
        else:
            logger.info(f"Processing iteration {counter}")
        
        time.sleep(2)

if __name__ == "__main__":
    main()
```

Create `Dockerfile`:

```dockerfile
FROM python:3.11-alpine
WORKDIR /app
COPY app.py .
CMD ["python", "-u", "app.py"]
```

Build and run:

```bash
docker build -t logging-app .
docker run -d --name logger logging-app

# Watch logs
docker logs -f logger
```

### Exercise 3: Container Inspection

```bash
# Full container inspection
docker inspect logger

# Specific information with format
docker inspect --format='{{.State.Status}}' logger
docker inspect --format='{{.State.Running}}' logger
docker inspect --format='{{.RestartCount}}' logger
docker inspect --format='{{.NetworkSettings.IPAddress}}' logger

# Multiple values
docker inspect --format='{{.Name}} {{.State.Status}} {{.RestartCount}}' logger

# JSON output for specific sections
docker inspect logger | grep -A 10 State
docker inspect logger | grep -A 20 Config
```

### Exercise 4: Execute Commands in Running Containers

```bash
# Start a web server
docker run -d --name webserver nginx

# Execute single command
docker exec webserver ls /etc/nginx

# Interactive shell
docker exec -it webserver sh

# Inside the container:
# ls -la
# cat /etc/nginx/nginx.conf
# ps aux
# netstat -tulpn
# exit

# Run as different user
docker exec -u root webserver whoami

# Execute with environment variables
docker exec -e MY_VAR=test webserver env | grep MY_VAR
```

### Exercise 5: Debugging a Failing Container

Create a container that fails:

```bash
mkdir failing-app
cd failing-app
```

Create `app.py`:

```python
import os
import sys

def main():
    # This will fail if env var is not set
    required_var = os.environ['REQUIRED_CONFIG']
    print(f"Config: {required_var}")

if __name__ == "__main__":
    main()
```

Create `Dockerfile`:

```dockerfile
FROM python:3.11-alpine
WORKDIR /app
COPY app.py .
CMD ["python", "app.py"]
```

Build and run (will fail):

```bash
docker build -t failing-app .
docker run --name failing failing-app

# Check why it failed
docker logs failing

# Inspect exit code
docker inspect --format='{{.State.ExitCode}}' failing

# Check error details
docker inspect failing | grep -A 10 State

# Fix and run again
docker run --name fixed -e REQUIRED_CONFIG=test failing-app
docker logs fixed
```

### Exercise 6: Container Stats and Resource Monitoring

```bash
# Start a few containers
docker run -d --name web1 nginx
docker run -d --name web2 nginx
docker run -d --name web3 nginx

# Real-time stats
docker stats

# Stats for specific container
docker stats web1

# Single snapshot (no streaming)
docker stats --no-stream

# Formatted output
docker stats --format "table {{.Container}}\t{{.CPUPerc}}\t{{.MemUsage}}"
```

### Exercise 7: Debugging Network Issues

Create network debugging setup:

```bash
# Create network
docker network create debug-net

# Run containers
docker run -d --name app1 --network debug-net nginx
docker run -d --name app2 --network debug-net nginx

# Use a debug container with networking tools
docker run -it --rm --network debug-net nicolaka/netshoot

# Inside debug container:
# ping app1
# curl app1
# nslookup app1
# traceroute app1
# netstat -tulpn
# tcpdump -i eth0
```

Alternatively, install tools in existing container:

```bash
docker exec -it app1 sh

# Inside container (if tools available):
# apk add curl
# curl app2
# apk add bind-tools
# nslookup app2
```

### Exercise 8: Health Checks and Status

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  web:
    image: nginx:alpine
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost"]
      interval: 10s
      timeout: 5s
      retries: 3
      start_period: 30s
    ports:
      - "8080:80"

  unhealthy:
    image: nginx:alpine
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost:9999"]
      interval: 5s
      timeout: 3s
      retries: 3
```

Run and monitor:

```bash
docker compose up -d

# Check health status
docker compose ps

# Watch health checks
watch docker compose ps

# Inspect health
docker inspect --format='{{.State.Health.Status}}' <container>
docker inspect <container> | grep -A 20 Health
```

### Exercise 9: Common Issues and Solutions

**Issue 1: Port Already in Use**

```bash
# Try to run on same port
docker run -d -p 8080:80 --name web1 nginx
docker run -d -p 8080:80 --name web2 nginx  # Fails!

# Solution: Use different port
docker run -d -p 8081:80 --name web2 nginx

# Or find what's using the port
netstat -ano | findstr :8080  # Windows
# lsof -i :8080  # Linux/Mac
```

**Issue 2: Container Exits Immediately**

```bash
# Run a container
docker run -d --name exits alpine echo "Hello"

# Check status
docker ps -a | grep exits

# Check logs
docker logs exits

# Check exit code
docker inspect --format='{{.State.ExitCode}}' exits
```

**Issue 3: Out of Disk Space**

```bash
# Check Docker disk usage
docker system df

# Detailed view
docker system df -v

# Clean up
docker system prune
docker system prune -a  # Remove unused images too
docker volume prune
```

**Issue 4: Container Can't Connect to Network**

```bash
# Check if container is on network
docker network inspect bridge

# Connect to network
docker network connect my-network container-name

# Check DNS
docker exec container-name nslookup other-container
```

### Exercise 10: Advanced Debugging Techniques

**Technique 1: Override Entrypoint for Debugging**

```bash
# Container that fails on startup
docker run -d --name failing-app myapp

# Override entrypoint to explore
docker run -it --entrypoint sh myapp

# Inside container, manually run commands to debug
```

**Technique 2: Attach to Running Container**

```bash
docker run -d --name attach-test alpine sh -c "while true; do echo hello; sleep 2; done"

# Attach to see output
docker attach attach-test

# Detach without stopping: Ctrl+P, Ctrl+Q
```

**Technique 3: Copy Files for Analysis**

```bash
# Copy logs out of container
docker cp webserver:/var/log/nginx/access.log ./access.log
docker cp webserver:/var/log/nginx/error.log ./error.log

# Analyze locally
cat error.log
```

**Technique 4: Export Container Filesystem**

```bash
# Export container filesystem
docker export webserver > webserver.tar

# Extract and examine
tar -xf webserver.tar
ls -la
```

## Challenge

Debug a complex application:

1. **Setup**: Create a Docker Compose application with:
   - Web server (Nginx)
   - Application (Python/Node.js)
   - Database (PostgreSQL)

2. **Introduce Issues**:
   - Wrong database credentials
   - Missing environment variable
   - Port conflict
   - Network connectivity problem

3. **Tasks**:
   - Identify each issue using logs and inspection
   - Document the debugging process
   - Fix all issues
   - Add health checks
   - Monitor the application

4. **Deliverables**:
   - Debugging checklist
   - Fixed docker-compose.yml
   - Health checks for all services
   - Monitoring solution

## Debugging Checklist

When a container fails, check:

1. ✅ **Logs**: `docker logs container-name`
2. ✅ **Status**: `docker ps -a`
3. ✅ **Exit Code**: `docker inspect --format='{{.State.ExitCode}}' container`
4. ✅ **Configuration**: `docker inspect container`
5. ✅ **Resources**: `docker stats container`
6. ✅ **Network**: `docker network inspect network-name`
7. ✅ **Disk Space**: `docker system df`
8. ✅ **Port Conflicts**: Check if port is already in use
9. ✅ **Environment Variables**: `docker exec container env`
10. ✅ **Health Check**: `docker inspect --format='{{.State.Health}}' container`

## Common Exit Codes

- `0` - Success
- `1` - Application error
- `125` - Docker daemon error
- `126` - Command cannot be executed
- `127` - Command not found
- `137` - Killed (OOM or manual kill)
- `139` - Segmentation fault
- `143` - Terminated (SIGTERM)

## Key Takeaways

- `docker logs` is your first debugging tool
- Use `docker exec` to explore running containers
- `docker inspect` provides detailed container information
- Health checks help detect issues automatically
- Monitor resource usage with `docker stats`
- Network issues can be debugged from within containers
- Exit codes indicate why containers stopped
- Use `--format` to extract specific information
- Override entrypoints for debugging failing containers
- Keep containers running during debugging

## Useful Commands Summary

```bash
# Logs
docker logs -f --tail 100 container

# Inspection
docker inspect container | less
docker inspect --format='{{json .State}}' container | python -m json.tool

# Debugging
docker exec -it container sh
docker stats container
docker top container

# Cleanup
docker system prune -a --volumes
docker system df

# Health
docker inspect --format='{{.State.Health.Status}}' container
```

## Cleanup

```bash
# Stop all containers
docker stop $(docker ps -aq)

# Remove all containers
docker rm $(docker ps -aq)

# Remove networks
docker network prune

# Remove volumes
docker volume prune

# Remove images
docker image prune -a

# Full cleanup
docker system prune -a --volumes
```

## Congratulations!

You've completed all 10 Docker labs! You now have solid fundamentals in:

- Docker basics and commands
- Working with images and containers
- Networking and volumes
- Building custom images
- Multi-stage builds
- Docker Compose
- Configuration management
- Debugging and troubleshooting

## Next Steps

- Practice building your own applications
- Explore Docker in production environments
- Learn about Docker Swarm or Kubernetes
- Study Docker security best practices
- Contribute to open-source Docker projects

Keep practicing and experimenting! 🐋
