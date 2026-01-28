# Lab 01: Introduction to Docker & Basic Commands

## Objectives
- Understand what Docker is and why it's useful
- Learn basic Docker commands
- Verify Docker installation
- Run your first container
- Explore Docker command structure

## Introduction

Docker is a platform that allows you to package, distribute, and run applications in containers. Containers are lightweight, standalone packages that include everything needed to run an application: code, runtime, system tools, libraries, and settings.

## Exercises

### Exercise 1: Verify Docker Installation

Check that Docker is properly installed:

```bash
docker --version
docker info
```

**Expected Output**: Version information and system details

### Exercise 2: Run Your First Container

Run the classic "Hello World" container:

```bash
docker run hello-world
```

**What happened?**
1. Docker looked for the `hello-world` image locally
2. Since it wasn't found, Docker pulled it from Docker Hub
3. Docker created a container from the image
4. The container executed and displayed a message

### Exercise 3: Basic Docker Commands

Try these essential commands:

```bash
# List running containers
docker ps

# List all containers (including stopped ones)
docker ps -a

# List downloaded images
docker images

# Get help on Docker commands
docker --help
docker run --help
```

### Exercise 4: Run an Interactive Container

Run a container and interact with it:

```bash
docker run -it ubuntu bash
```

Inside the container, try:
```bash
ls
pwd
echo "Hello from inside a container!"
exit
```

**Flags explained:**
- `-i`: Interactive mode (keeps STDIN open)
- `-t`: Allocates a pseudo-TTY (terminal)

### Exercise 5: Run a Container in the Background

Run a container in detached mode:

```bash
docker run -d nginx
```

**Flag explained:**
- `-d`: Detached mode (runs in background)

List running containers:
```bash
docker ps
```

### Exercise 6: Stop and Remove Containers

Stop a running container:
```bash
docker stop <container_id_or_name>
```

Remove a stopped container:
```bash
docker rm <container_id_or_name>
```

**Tip**: You only need the first few characters of the container ID!

### Exercise 7: Remove Images

Remove an image:
```bash
docker rmi hello-world
```

**Note**: You can't remove an image if a container (even stopped) is using it.

## Challenge

1. Pull the `alpine` image (a very small Linux distribution)
2. Run it interactively
3. Explore the container (`ls`, `cd`, etc.)
4. Exit the container
5. List all containers to find yours
6. Remove the container
7. Remove the alpine image

## Key Takeaways

- `docker run` creates and starts a container
- `docker ps` shows running containers
- `docker ps -a` shows all containers
- `docker images` lists local images
- Use `-it` for interactive containers
- Use `-d` for background containers
- `docker stop` and `docker rm` manage containers
- `docker rmi` removes images

## Cleanup

Remove all stopped containers:
```bash
docker container prune
```

Remove unused images:
```bash
docker image prune
```

## Next Steps

Proceed to [Lab 02](../lab02/README.md) to learn more about Docker images!
