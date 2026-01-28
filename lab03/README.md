# Lab 03: Running and Managing Containers

## Objectives
- Master container lifecycle management
- Learn naming and labeling conventions
- Execute commands in running containers
- Copy files between host and containers
- Monitor container resources

## Introduction

Containers are running instances of Docker images. Understanding how to manage them effectively is crucial for working with Docker.

## Exercises

### Exercise 1: Container Naming

Run containers with custom names:

```bash
# Without a name (Docker generates one)
docker run -d nginx

# With a custom name
docker run -d --name my-web-server nginx

# List containers to see the difference
docker ps
```

**Best Practice**: Always name your containers for easier management!

### Exercise 2: Container Lifecycle Commands

```bash
# Start a container
docker run -d --name test-nginx nginx

# Stop the container
docker stop test-nginx

# Start it again
docker start test-nginx

# Restart the container
docker restart test-nginx

# Pause the container
docker pause test-nginx

# Unpause it
docker unpause test-nginx

# Stop and remove in one command
docker rm -f test-nginx
```

### Exercise 3: Execute Commands in Running Containers

Start a web server:
```bash
docker run -d --name webserver nginx
```

Execute commands inside the running container:
```bash
# Run a single command
docker exec webserver ls /usr/share/nginx/html

# Open an interactive shell
docker exec -it webserver bash
```

Inside the container, try:
```bash
cd /usr/share/nginx/html
ls
cat index.html
exit
```

### Exercise 4: View Container Logs

```bash
# View logs
docker logs webserver

# Follow logs in real-time
docker logs -f webserver

# View last 10 lines
docker logs --tail 10 webserver

# View logs with timestamps
docker logs -t webserver
```

**Tip**: Press Ctrl+C to stop following logs.

### Exercise 5: Copy Files Between Host and Container

```bash
# Create a custom HTML file on your host
echo "<h1>Hello from Docker Lab!</h1>" > custom.html

# Copy file to container
docker cp custom.html webserver:/usr/share/nginx/html/index.html

# Copy file from container
docker cp webserver:/etc/nginx/nginx.conf ./nginx.conf

# Verify the change (open browser to http://localhost:8080)
docker stop webserver
docker rm webserver
docker run -d --name webserver -p 8080:80 nginx
docker cp custom.html webserver:/usr/share/nginx/html/index.html
```

### Exercise 6: Inspect Containers

Get detailed information:

```bash
docker inspect webserver

# Get specific information using format
docker inspect --format='{{.State.Status}}' webserver
docker inspect --format='{{.NetworkSettings.IPAddress}}' webserver
docker inspect --format='{{.Config.Image}}' webserver
```

### Exercise 7: Container Resource Usage

View container stats:

```bash
# Real-time stats for all containers
docker stats

# Stats for specific container
docker stats webserver

# Stats without streaming (one snapshot)
docker stats --no-stream
```

### Exercise 8: Port Mapping

```bash
# Map single port
docker run -d --name web1 -p 8080:80 nginx

# Map multiple ports
docker run -d --name web2 -p 8081:80 -p 8443:443 nginx

# Map to random port
docker run -d --name web3 -P nginx

# See which ports are mapped
docker port web3
```

### Exercise 9: Environment Variables

```bash
# Set environment variables
docker run -d --name mysql-db \
  -e MYSQL_ROOT_PASSWORD=secret123 \
  -e MYSQL_DATABASE=myapp \
  mysql:8

# View environment variables
docker exec mysql-db env
```

### Exercise 10: Container Labels

```bash
# Add labels to containers
docker run -d --name labeled-app \
  --label environment=production \
  --label version=1.0 \
  --label team=backend \
  nginx

# Filter containers by label
docker ps --filter "label=environment=production"

# Inspect labels
docker inspect --format='{{.Config.Labels}}' labeled-app
```

## Challenge

Create a complete web application setup:

1. Run an Nginx container named `frontend`:
   - Map port 8080 to container port 80
   - Add labels: `tier=frontend`, `app=myapp`
   - Set environment variable: `ENVIRONMENT=development`

2. Create a custom HTML file and copy it to the container

3. View the logs to confirm it's running

4. Execute a command to check the Nginx version inside the container

5. Check the container's resource usage

6. Export container stats to analyze

7. Stop and remove the container

## Key Takeaways

- Always name your containers with `--name`
- Use `docker exec` to run commands in running containers
- Use `docker logs` to troubleshoot issues
- Use `docker cp` to transfer files
- Use `docker inspect` for detailed container information
- Use `docker stats` to monitor resource usage
- Environment variables configure containerized applications
- Labels help organize and filter containers
- Port mapping with `-p` exposes services

## Cleanup

```bash
# Stop all running containers
docker stop $(docker ps -q)

# Remove all containers
docker container prune -f

# Remove the custom HTML file
rm custom.html nginx.conf  # Linux/Mac
del custom.html nginx.conf  # Windows
```

## Next Steps

Proceed to [Lab 04](../lab04/README.md) to learn about Docker networking!
