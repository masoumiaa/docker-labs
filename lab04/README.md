# Lab 04: Container Networking Basics

## Objectives
- Understand Docker networking concepts
- Create and manage Docker networks
- Connect containers to networks
- Enable container-to-container communication
- Explore different network drivers

## Introduction

Docker networking allows containers to communicate with each other and the outside world. By default, Docker provides several network drivers for different use cases.

## Exercises

### Exercise 1: List and Inspect Default Networks

Docker creates three networks by default:

```bash
# List all networks
docker network ls

# Inspect the bridge network
docker network inspect bridge
```

**Default Networks:**
- `bridge` - Default network for containers
- `host` - Uses host's network directly
- `none` - No networking

### Exercise 2: Container Networking Basics

Run containers and check their network settings:

```bash
# Run a container (uses default bridge network)
docker run -d --name app1 nginx

# Find the container's IP address
docker inspect --format='{{.NetworkSettings.IPAddress}}' app1

# Inspect full network settings
docker inspect app1 | grep -A 20 Networks
```

### Exercise 3: Container-to-Container Communication (Default Bridge)

```bash
# Run two containers
docker run -d --name web1 nginx
docker run -d --name web2 nginx

# Try to ping one container from another (by IP)
docker exec web1 ping -c 3 $(docker inspect --format='{{.NetworkSettings.IPAddress}}' web2)
```

**Note**: On default bridge network, containers can communicate by IP but NOT by name!

### Exercise 4: Create a Custom Bridge Network

Custom networks provide DNS resolution:

```bash
# Create a custom network
docker network create my-network

# List networks
docker network ls

# Inspect your network
docker network inspect my-network
```

### Exercise 5: Run Containers on Custom Network

```bash
# Run containers on custom network
docker run -d --name app1 --network my-network nginx
docker run -d --name app2 --network my-network nginx

# Ping by container name (DNS resolution works!)
docker exec app1 ping -c 3 app2
docker exec app2 ping -c 3 app1
```

**Key Advantage**: Containers can communicate using container names!

### Exercise 6: Connect Existing Containers to Networks

```bash
# Run a container on default network
docker run -d --name app3 nginx

# Connect it to custom network
docker network connect my-network app3

# Now app3 is on TWO networks!
docker inspect app3 | grep -A 20 Networks

# Test connectivity
docker exec app3 ping -c 3 app1
```

### Exercise 7: Disconnect from Network

```bash
# Disconnect from custom network
docker network disconnect my-network app3

# Verify it's disconnected
docker inspect app3 | grep -A 20 Networks
```

### Exercise 8: Multi-Container Application

Create a simple web application with a web server and database:

```bash
# Create an application network
docker network create webapp-network

# Run a MySQL database
docker run -d \
  --name mysql-db \
  --network webapp-network \
  -e MYSQL_ROOT_PASSWORD=secret \
  -e MYSQL_DATABASE=appdb \
  mysql:8

# Run a web application (WordPress as example)
docker run -d \
  --name wordpress \
  --network webapp-network \
  -p 8080:80 \
  -e WORDPRESS_DB_HOST=mysql-db \
  -e WORDPRESS_DB_NAME=appdb \
  -e WORDPRESS_DB_USER=root \
  -e WORDPRESS_DB_PASSWORD=secret \
  wordpress

# Check logs
docker logs wordpress
```

**Note**: WordPress connects to MySQL using the hostname `mysql-db`!

### Exercise 9: Host Network

Use the host's network directly (Linux only, limited on Windows/Mac):

```bash
# Run container with host network
docker run -d --name host-app --network host nginx
```

**Warning**: This bypasses Docker networking and uses host's network interface directly.

### Exercise 10: Network Troubleshooting

```bash
# Install networking tools in a container
docker run -it --rm --network my-network nicolaka/netshoot

# Inside the container, try:
# ping app1
# dig app1
# nslookup app2
# curl app1
# exit when done
```

## Challenge

Build a three-tier application network:

1. Create a network called `app-tier-network`

2. Run three containers:
   - Database: MySQL or PostgreSQL (backend tier)
   - API: Any API container (middle tier)
   - Web: Nginx (frontend tier)

3. Ensure all containers are on the same network

4. Verify they can communicate by container name

5. Map only the web container to a host port

6. Test connectivity between all tiers

7. Document the network topology

## Key Takeaways

- Docker networks enable container communication
- Default bridge network: containers communicate by IP only
- Custom bridge networks: containers communicate by name (DNS)
- Use `docker network create` to create custom networks
- Use `--network` flag when running containers
- Use `docker network connect/disconnect` for running containers
- Container names act as hostnames on custom networks
- Multi-container apps should use custom networks
- Always isolate applications in separate networks for security

## Cleanup

```bash
# Stop and remove all containers
docker stop $(docker ps -aq)
docker rm $(docker ps -aq)

# Remove custom networks
docker network rm my-network webapp-network app-tier-network

# Verify cleanup
docker network ls
```

## Next Steps

Proceed to [Lab 05](../lab05/README.md) to learn about Docker volumes and data persistence!
