# Lab 08: Docker Compose Basics

## Objectives
- Understand Docker Compose and its benefits
- Write docker-compose.yml files
- Manage multi-container applications
- Use Docker Compose commands
- Configure services, networks, and volumes
- Work with environment variables

## Introduction

Docker Compose is a tool for defining and running multi-container Docker applications. Using a YAML file, you can configure all your application's services, networks, and volumes in one place.

## Exercises

### Exercise 1: Install and Verify Docker Compose

```bash
# Check Docker Compose version
docker compose version
```

**Note**: Modern Docker installations include Compose V2 (`docker compose`).

### Exercise 2: Your First Compose File

Create a directory:

```bash
mkdir compose-intro
cd compose-intro
```

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
```

Run it:

```bash
# Start services
docker compose up

# Or in detached mode
docker compose up -d

# Check status
docker compose ps

# Stop services
docker compose down
```

### Exercise 3: Multi-Container Application

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/share/nginx/html
    depends_on:
      - api

  api:
    image: node:18-alpine
    working_dir: /app
    volumes:
      - ./api:/app
    command: node server.js
    ports:
      - "3000:3000"
```

Create `html/index.html`:

```html
<!DOCTYPE html>
<html>
<head><title>Docker Compose Demo</title></head>
<body>
  <h1>Hello from Docker Compose!</h1>
  <button onclick="fetch('http://localhost:3000').then(r=>r.text()).then(alert)">
    Call API
  </button>
</body>
</html>
```

Create `api/server.js`:

```javascript
const http = require('http');
const server = http.createServer((req, res) => {
  res.writeHead(200, {'Content-Type': 'text/plain'});
  res.end('Hello from API!');
});
server.listen(3000, () => console.log('API running on 3000'));
```

Run:

```bash
docker compose up -d
```

### Exercise 4: Database and Application

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: myapp
    volumes:
      - postgres-data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  adminer:
    image: adminer
    ports:
      - "8080:8080"
    depends_on:
      - db

volumes:
  postgres-data:
```

Run and access Adminer at http://localhost:8080:
- System: PostgreSQL
- Server: db
- Username: admin
- Password: secret
- Database: myapp

### Exercise 5: WordPress with MySQL

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  wordpress:
    image: wordpress:latest
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wordpress-data:/var/www/html
    depends_on:
      - db

  db:
    image: mysql:8.0
    environment:
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress
      MYSQL_ROOT_PASSWORD: rootpassword
    volumes:
      - db-data:/var/lib/mysql

volumes:
  wordpress-data:
  db-data:
```

### Exercise 6: Environment Variables

Create `.env` file:

```env
DB_USER=admin
DB_PASSWORD=secret123
DB_NAME=myapp
APP_PORT=8080
```

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: ${DB_NAME}

  app:
    image: nginx:alpine
    ports:
      - "${APP_PORT}:80"
```

**Note**: Add `.env` to `.gitignore` for security!

### Exercise 7: Custom Networks

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  frontend:
    image: nginx:alpine
    networks:
      - frontend-network
      - backend-network

  backend:
    image: node:18-alpine
    command: sleep infinity
    networks:
      - backend-network

  database:
    image: postgres:15-alpine
    environment:
      POSTGRES_PASSWORD: secret
    networks:
      - backend-network

networks:
  frontend-network:
    driver: bridge
  backend-network:
    driver: bridge
```

### Exercise 8: Build Services from Dockerfile

Create project structure:

```bash
mkdir app
```

Create `app/Dockerfile`:

```dockerfile
FROM python:3.11-alpine
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "app.py"]
```

Create `app/requirements.txt`:

```
flask==3.0.0
```

Create `app/app.py`:

```python
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello():
    return 'Built with Docker Compose!'

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  app:
    build:
      context: ./app
      dockerfile: Dockerfile
    ports:
      - "5000:5000"
    volumes:
      - ./app:/app
```

Build and run:

```bash
docker compose up --build
```

### Exercise 9: Docker Compose Commands

```bash
# Start services
docker compose up -d

# View logs
docker compose logs
docker compose logs -f app
docker compose logs --tail 50

# List services
docker compose ps

# Execute commands in services
docker compose exec app sh
docker compose exec db psql -U postgres

# Stop services (keeps containers)
docker compose stop

# Start stopped services
docker compose start

# Restart services
docker compose restart

# Stop and remove containers, networks
docker compose down

# Stop and remove everything including volumes
docker compose down -v

# Build or rebuild services
docker compose build
docker compose build --no-cache

# Scale services
docker compose up -d --scale app=3
```

### Exercise 10: Health Checks

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_PASSWORD: secret
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5
```

Check health:

```bash
docker compose ps
docker inspect <container_id> | grep -A 10 Health
```

## Challenge

Create a complete three-tier application:

1. **Frontend**: Nginx serving static files
   - Custom HTML page
   - Connects to API

2. **Backend**: Python/Node.js API
   - Build from Dockerfile
   - Environment variables from .env
   - Connects to database

3. **Database**: PostgreSQL or MySQL
   - Persistent data with volumes
   - Health check

4. **Requirements**:
   - All services in docker-compose.yml
   - Custom networks (frontend and backend)
   - Health checks for all services
   - Environment variables
   - Volume for database persistence
   - Build backend from Dockerfile

## Key Takeaways

- Compose simplifies multi-container management
- YAML defines services, networks, and volumes
- `docker compose up` starts everything
- `docker compose down` stops and cleans up
- Services can reference each other by name
- Use `.env` for environment variables
- `depends_on` controls startup order
- `volumes` persist data
- `networks` isolate services
- `build` can build from Dockerfile
- Health checks ensure service readiness
- Scale services with `--scale`

## Compose File Reference

```yaml
version: '3.8'

services:
  service-name:
    image: image:tag           # Pre-built image
    build: ./dir               # Build from Dockerfile
    ports:
      - "host:container"       # Port mapping
    volumes:
      - vol-name:/path         # Named volume
      - ./host:/container      # Bind mount
    environment:
      KEY: value               # Environment variables
    env_file: .env             # Load from file
    networks:
      - network-name           # Connect to network
    depends_on:
      - other-service          # Startup order
    command: ["cmd", "arg"]    # Override CMD
    restart: always            # Restart policy

networks:
  network-name:
    driver: bridge

volumes:
  vol-name:
```

## Cleanup

```bash
# Stop and remove everything
docker compose down -v

# Remove all images built by compose
docker compose down --rmi all
```

## Next Steps

Proceed to [Lab 09](../lab09/README.md) to learn about environment variables and configuration!
