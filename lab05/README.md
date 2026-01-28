# Lab 05: Docker Volumes and Data Persistence

## Objectives
- Understand Docker storage and data persistence
- Create and manage volumes
- Mount volumes to containers
- Use bind mounts for development
- Share data between containers
- Backup and restore volumes

## Introduction

By default, container data is lost when the container is removed. Docker volumes provide a way to persist data beyond the container lifecycle.

## Exercises

### Exercise 1: The Problem - No Persistence

See what happens without volumes:

```bash
# Run a MySQL container
docker run -d --name temp-db \
  -e MYSQL_ROOT_PASSWORD=password \
  mysql:8

# Create a database
docker exec -it temp-db mysql -ppassword -e "CREATE DATABASE testdb;"
docker exec -it temp-db mysql -ppassword -e "SHOW DATABASES;"

# Remove the container
docker rm -f temp-db

# Run it again
docker run -d --name temp-db \
  -e MYSQL_ROOT_PASSWORD=password \
  mysql:8

# The database is gone!
docker exec -it temp-db mysql -ppassword -e "SHOW DATABASES;"
```

### Exercise 2: Create and List Volumes

```bash
# Create a volume
docker volume create my-data

# List all volumes
docker volume ls

# Inspect the volume
docker volume inspect my-data
```

### Exercise 3: Use Volumes with Containers

```bash
# Run MySQL with a named volume
docker run -d --name persistent-db \
  -e MYSQL_ROOT_PASSWORD=password \
  -v my-data:/var/lib/mysql \
  mysql:8

# Create a database
docker exec -it persistent-db mysql -ppassword -e "CREATE DATABASE testdb;"
docker exec -it persistent-db mysql -ppassword -e "SHOW DATABASES;"

# Remove the container
docker rm -f persistent-db

# Run a new container with the SAME volume
docker run -d --name new-db \
  -e MYSQL_ROOT_PASSWORD=password \
  -v my-data:/var/lib/mysql \
  mysql:8

# The database persists!
docker exec -it new-db mysql -ppassword -e "SHOW DATABASES;"
```

### Exercise 4: Anonymous Volumes

```bash
# Docker creates anonymous volumes when you specify a path without a name
docker run -d --name temp-container -v /data nginx

# List volumes (you'll see an anonymous volume)
docker volume ls

# Inspect container to see the volume
docker inspect temp-container | grep -A 10 Mounts
```

### Exercise 5: Bind Mounts

Bind mounts link a host directory to a container:

```bash
# Create a directory on host
mkdir -p webapp
echo "<h1>Hello from Bind Mount!</h1>" > webapp/index.html

# Mount the directory to container
docker run -d --name web \
  -p 8080:80 \
  -v ${PWD}/webapp:/usr/share/nginx/html \
  nginx

# Open browser to http://localhost:8080

# Edit the file on host
echo "<h1>Updated content!</h1>" > webapp/index.html

# Refresh browser - changes are immediate!
```

**On Windows PowerShell**, use `${PWD}` or full path like `C:\Users\YourName\path`

### Exercise 6: Read-Only Volumes

```bash
# Mount volume as read-only
docker run -d --name readonly-web \
  -p 8081:80 \
  -v ${PWD}/webapp:/usr/share/nginx/html:ro \
  nginx

# Try to modify file inside container (will fail)
docker exec readonly-web touch /usr/share/nginx/html/newfile.txt
```

### Exercise 7: Share Volumes Between Containers

```bash
# Create a volume
docker volume create shared-data

# Container 1 writes to the volume
docker run -d --name writer \
  -v shared-data:/data \
  alpine sh -c "while true; do date >> /data/log.txt; sleep 5; done"

# Container 2 reads from the volume
docker run -d --name reader \
  -v shared-data:/data:ro \
  alpine sh -c "while true; do tail -5 /data/log.txt; sleep 10; done"

# View logs from reader
docker logs -f reader
```

### Exercise 8: Volume from Another Container

```bash
# Create a data container
docker run -d --name data-container \
  -v /app/data \
  alpine sh -c "echo 'Data from container' > /app/data/file.txt; sleep infinity"

# Use volumes from data-container
docker run --name app1 --volumes-from data-container \
  alpine cat /app/data/file.txt

docker run --name app2 --volumes-from data-container \
  alpine cat /app/data/file.txt
```

### Exercise 9: Backup a Volume

```bash
# Create a volume with data
docker volume create backup-test
docker run --rm -v backup-test:/data alpine sh -c "echo 'Important data' > /data/important.txt"

# Backup the volume
docker run --rm \
  -v backup-test:/source:ro \
  -v ${PWD}:/backup \
  alpine tar czf /backup/backup.tar.gz -C /source .

# Verify backup file
ls -lh backup.tar.gz
```

### Exercise 10: Restore a Volume

```bash
# Create a new volume
docker volume create restored-volume

# Restore from backup
docker run --rm \
  -v restored-volume:/target \
  -v ${PWD}:/backup \
  alpine sh -c "cd /target && tar xzf /backup/backup.tar.gz"

# Verify restored data
docker run --rm -v restored-volume:/data alpine cat /data/important.txt
```

## Challenge

Create a complete data persistence solution:

1. Create a network called `app-network`

2. Create two volumes:
   - `postgres-data` for database
   - `app-uploads` for file uploads

3. Run a PostgreSQL container:
   - Use the `postgres-data` volume
   - Connect to `app-network`
   - Set appropriate environment variables

4. Create a local directory for web content

5. Run a web server container:
   - Use bind mount for web content (development)
   - Use the `app-uploads` volume for uploads
   - Connect to `app-network`

6. Test data persistence by stopping and restarting containers

7. Create a backup of both volumes

## Key Takeaways

- Volumes persist data beyond container lifecycle
- Named volumes: `docker volume create` and `-v name:/path`
- Anonymous volumes: `-v /path` (Docker generates name)
- Bind mounts: `-v /host/path:/container/path` (development)
- Use `:ro` flag for read-only mounts
- Volumes can be shared between multiple containers
- `--volumes-from` shares volumes from another container
- Always backup important volume data
- Bind mounts are best for development
- Named volumes are best for production

## Cleanup

```bash
# Stop and remove containers
docker stop $(docker ps -aq)
docker rm $(docker ps -aq)

# Remove volumes
docker volume rm my-data shared-data backup-test restored-volume postgres-data app-uploads

# Remove backup file
rm backup.tar.gz

# Remove webapp directory
rm -rf webapp
```

## Next Steps

Proceed to [Lab 06](../lab06/README.md) to learn about building custom Docker images!
