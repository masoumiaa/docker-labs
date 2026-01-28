# Lab 02: Working with Docker Images

## Objectives
- Understand what Docker images are
- Learn how to search for and pull images from Docker Hub
- Explore image layers and tags
- Manage local images
- Understand image naming conventions

## Introduction

A Docker image is a read-only template that contains everything needed to run an application. Images are built from a series of layers, making them efficient and fast to distribute.

## Exercises

### Exercise 1: Search for Images on Docker Hub

Search for images from the command line:

```bash
# Search for nginx images
docker search nginx

# Search for official images only
docker search --filter "is-official=true" nginx
```

Visit Docker Hub in your browser: https://hub.docker.com/

### Exercise 2: Pull Images

Pull specific images from Docker Hub:

```bash
# Pull the latest nginx image
docker pull nginx

# Pull a specific version (tag)
docker pull nginx:1.25

# Pull a different variant
docker pull nginx:alpine
```

List your images:
```bash
docker images
```

### Exercise 3: Understanding Image Tags

Tags are versions or variants of an image.

```bash
# Pull different Python versions
docker pull python:3.11
docker pull python:3.10
docker pull python:3.11-slim
docker pull python:3.11-alpine
```

Check the size differences:
```bash
docker images | grep python
```

**Common tag patterns:**
- `latest` - Most recent stable version (default)
- `1.25`, `3.11` - Specific version numbers
- `alpine` - Minimal Linux distribution (smaller)
- `slim` - Reduced size, fewer packages
- `bookworm`, `bullseye` - Debian version names

### Exercise 4: Inspect Images

Get detailed information about an image:

```bash
docker image inspect nginx
```

View image history (layers):
```bash
docker history nginx
```

### Exercise 5: Image Naming Convention

Format: `[registry]/[username]/[repository]:[tag]`

Examples:
- `nginx` = `docker.io/library/nginx:latest`
- `nginx:alpine` = `docker.io/library/nginx:alpine`
- `myusername/myapp:v1.0`

Official images don't need a username.

### Exercise 6: Run Containers from Different Images

```bash
# Run different web servers
docker run -d -p 8080:80 --name web1 nginx
docker run -d -p 8081:80 --name web2 httpd
docker run -d -p 8082:80 --name web3 nginx:alpine
```

**New flag:**
- `-p HOST_PORT:CONTAINER_PORT`: Maps ports

Check running containers:
```bash
docker ps
```

Open your browser to:
- http://localhost:8080
- http://localhost:8081
- http://localhost:8082

### Exercise 7: Tag Images

Create your own tags for images:

```bash
# Tag an existing image
docker tag nginx mynginx:v1.0
docker tag nginx mynginx:production

# List images
docker images | grep mynginx
```

### Exercise 8: Save and Load Images

Export an image to a file:
```bash
docker save nginx -o nginx.tar
```

Remove the image:
```bash
docker rmi nginx
```

Load the image from file:
```bash
docker load -i nginx.tar
```

## Challenge

1. Search for the `redis` image on Docker Hub
2. Pull three different versions of Redis
3. Compare their sizes
4. Inspect one of them to find:
   - The exposed port
   - The default command
   - The working directory
5. Run a Redis container in detached mode
6. Tag it with your own custom name
7. Save it to a tar file

## Key Takeaways

- Docker Hub is the default registry for images
- Use `docker pull` to download images
- Tags specify versions or variants of images
- Alpine images are typically much smaller
- `docker images` lists all local images
- Image layers make Docker efficient
- You can tag images with custom names
- Images can be saved and loaded as tar files

## Cleanup

Stop and remove all containers:
```bash
docker stop $(docker ps -aq)
docker rm $(docker ps -aq)
```

Remove unused images:
```bash
docker image prune -a
```

Delete the tar file:
```bash
rm nginx.tar  # On Linux/Mac
del nginx.tar  # On Windows
```

## Next Steps

Proceed to [Lab 03](../lab03/README.md) to learn about running and managing containers!
