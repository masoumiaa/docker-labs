# Lab 09: Environment Variables and Configuration

## Objectives
- Master environment variable usage in Docker
- Configure containers for different environments
- Use .env files effectively
- Implement configuration best practices
- Handle secrets securely
- Create environment-specific configurations

## Introduction

Environment variables are a crucial part of container configuration. They allow you to configure applications without modifying code or rebuilding images, making containers portable across different environments.

## Exercises

### Exercise 1: Basic Environment Variables

Run containers with environment variables:

```bash
# Using -e flag
docker run -e MY_VAR=hello -e APP_ENV=production alpine env

# Multiple variables
docker run \
  -e DB_HOST=localhost \
  -e DB_PORT=5432 \
  -e DB_NAME=myapp \
  alpine env | grep DB
```

### Exercise 2: Environment Variables in Dockerfile

Create `Dockerfile`:

```dockerfile
FROM alpine:latest

# Set build-time variables
ARG VERSION=1.0

# Set environment variables
ENV APP_VERSION=${VERSION}
ENV APP_NAME=myapp
ENV LOG_LEVEL=info

# Environment variables persist in containers
CMD env
```

Build and run:

```bash
docker build --build-arg VERSION=2.0 -t env-test .
docker run env-test
```

### Exercise 3: Using .env Files

Create `.env`:

```env
# Database Configuration
DB_HOST=postgres
DB_PORT=5432
DB_USER=admin
DB_PASSWORD=secret123
DB_NAME=production_db

# Application Configuration
APP_PORT=8080
APP_ENV=production
LOG_LEVEL=info
DEBUG=false

# API Keys (for demo only - use secrets in production!)
API_KEY=abc123xyz
JWT_SECRET=your-secret-key
```

Run with env file:

```bash
docker run --env-file .env alpine env
```

### Exercise 4: Environment-Specific Configuration

Create three environment files:

`dev.env`:

```env
APP_ENV=development
DB_HOST=localhost
DB_NAME=dev_db
DEBUG=true
LOG_LEVEL=debug
API_RATE_LIMIT=1000
```

`staging.env`:

```env
APP_ENV=staging
DB_HOST=staging-db.example.com
DB_NAME=staging_db
DEBUG=false
LOG_LEVEL=info
API_RATE_LIMIT=500
```

`prod.env`:

```env
APP_ENV=production
DB_HOST=prod-db.example.com
DB_NAME=prod_db
DEBUG=false
LOG_LEVEL=warn
API_RATE_LIMIT=100
```

Run for different environments:

```bash
# Development
docker run --env-file dev.env alpine env

# Staging
docker run --env-file staging.env alpine env

# Production
docker run --env-file prod.env alpine env
```

### Exercise 5: Python Application with Environment Variables

Create project structure:

```bash
mkdir python-config
cd python-config
```

Create `app.py`:

```python
import os
from flask import Flask, jsonify

app = Flask(__name__)

# Read environment variables
config = {
    'environment': os.getenv('APP_ENV', 'development'),
    'database': {
        'host': os.getenv('DB_HOST', 'localhost'),
        'port': os.getenv('DB_PORT', '5432'),
        'name': os.getenv('DB_NAME', 'myapp'),
        'user': os.getenv('DB_USER', 'user')
    },
    'debug': os.getenv('DEBUG', 'false').lower() == 'true',
    'log_level': os.getenv('LOG_LEVEL', 'info'),
    'api_key': os.getenv('API_KEY', 'not-set')
}

@app.route('/')
def home():
    return jsonify(config)

@app.route('/health')
def health():
    return jsonify({'status': 'healthy', 'environment': config['environment']})

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000, debug=config['debug'])
```

Create `requirements.txt`:

```
flask==3.0.0
```

Create `Dockerfile`:

```dockerfile
FROM python:3.11-alpine

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY app.py .

# Default values (can be overridden)
ENV APP_ENV=development
ENV DB_HOST=localhost
ENV DB_PORT=5432
ENV DEBUG=false

EXPOSE 5000

CMD ["python", "app.py"]
```

Build and run:

```bash
docker build -t python-config .

# Run with different configurations
docker run -p 5000:5000 -e APP_ENV=development -e DEBUG=true python-config
```

Test: http://localhost:5000

### Exercise 6: Docker Compose with Environment Variables

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "${APP_PORT:-5000}:5000"
    environment:
      APP_ENV: ${APP_ENV}
      DB_HOST: ${DB_HOST}
      DB_PORT: ${DB_PORT}
      DB_NAME: ${DB_NAME}
      DB_USER: ${DB_USER}
      DB_PASSWORD: ${DB_PASSWORD}
      DEBUG: ${DEBUG}
      LOG_LEVEL: ${LOG_LEVEL}

  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: ${DB_NAME}
    volumes:
      - db-data:/var/lib/postgresql/data

volumes:
  db-data:
```

Run with different environments:

```bash
# Development
docker compose --env-file dev.env up

# Staging
docker compose --env-file staging.env up

# Production
docker compose --env-file prod.env up
```

### Exercise 7: Configuration Files vs Environment Variables

Create `config.yml`:

```yaml
app:
  name: myapp
  port: 5000

database:
  pool_size: 10
  timeout: 30
```

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  app:
    image: python:3.11-alpine
    volumes:
      - ./config.yml:/app/config.yml:ro
    environment:
      CONFIG_FILE: /app/config.yml
      DB_HOST: ${DB_HOST}
      DB_PASSWORD: ${DB_PASSWORD}
    command: cat /app/config.yml
```

**Best Practice**: 
- Config files: Static configuration (structure, features)
- Environment variables: Environment-specific values (credentials, hosts)

### Exercise 8: Variable Substitution and Defaults

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  app:
    image: nginx:alpine
    ports:
      # Use variable or default to 8080
      - "${PORT:-8080}:80"
    environment:
      # Variable substitution
      - APP_NAME=${APP_NAME:-defaultapp}
      # Required variable (fails if not set)
      - API_KEY=${API_KEY:?API_KEY is required}
      # Concatenation
      - DATABASE_URL=postgres://${DB_USER}:${DB_PASS}@${DB_HOST}/${DB_NAME}
```

### Exercise 9: Multi-Stage with Different Configs

Create `Dockerfile.multi`:

```dockerfile
# Base stage
FROM node:18-alpine AS base
WORKDIR /app
COPY package*.json ./

# Development stage
FROM base AS development
ENV NODE_ENV=development
RUN npm install
COPY . .
CMD ["npm", "run", "dev"]

# Build stage
FROM base AS build
RUN npm ci --only=production
COPY . .
RUN npm run build

# Production stage
FROM node:18-alpine AS production
ENV NODE_ENV=production
WORKDIR /app
COPY --from=build /app/dist ./dist
COPY --from=build /app/node_modules ./node_modules
CMD ["node", "dist/server.js"]
```

Build for different targets:

```bash
# Development
docker build --target development -t myapp:dev .

# Production
docker build --target production -t myapp:prod .
```

### Exercise 10: Security Best Practices

**❌ Bad Practice**:

```dockerfile
# Never hardcode secrets!
ENV DB_PASSWORD=secret123
ENV API_KEY=abc123xyz
```

**✅ Good Practice**:

```dockerfile
# Provide defaults for non-sensitive values only
ENV LOG_LEVEL=info
ENV APP_PORT=5000

# Secrets should be passed at runtime
# ENV DB_PASSWORD - NOT SET IN IMAGE
```

Use Docker secrets (with Swarm) or external secret management:

```yaml
version: '3.8'

services:
  app:
    image: myapp
    environment:
      # Non-sensitive
      APP_ENV: production
      # Reference secret file
      DB_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

## Challenge

Create a complete configurable application:

1. **Application**: Web API (any language)
   - Read configuration from environment variables
   - Support multiple environments (dev, staging, prod)
   - Log configuration on startup (hide secrets)

2. **Configuration**:
   - Database connection (host, port, user, password, database)
   - API settings (port, rate limit, timeout)
   - Feature flags (enable_feature_x, enable_feature_y)
   - Logging (level, format)

3. **Files**:
   - `.env.development`
   - `.env.staging`
   - `.env.production`
   - `docker-compose.yml` that uses variables
   - `.env.example` (template without secrets)

4. **Requirements**:
   - Never commit actual secrets
   - Use sensible defaults
   - Validate required variables
   - Document all variables in README

## Best Practices

1. **Never commit secrets** - Use .env.example as template
2. **Use defaults for non-sensitive values** - Makes containers easier to run
3. **Validate required variables** - Fail fast if missing
4. **Document all variables** - In README or comments
5. **Use meaningful names** - DB_HOST, not H
6. **Group related variables** - Prefix with category (DB_, APP_, REDIS_)
7. **Use consistent naming** - UPPER_SNAKE_CASE
8. **Separate config by environment** - Different .env files
9. **Use secrets management for production** - Vault, AWS Secrets Manager
10. **Log configuration on startup** - Makes debugging easier

## Configuration Template

`.env.example`:

```env
# Application
APP_NAME=myapp
APP_ENV=development
APP_PORT=8080
DEBUG=false
LOG_LEVEL=info

# Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=myapp
DB_USER=user
DB_PASSWORD=changeme

# API
API_KEY=your-api-key-here
API_TIMEOUT=30
API_RATE_LIMIT=100

# Features
ENABLE_FEATURE_X=false
ENABLE_FEATURE_Y=true
```

## Key Takeaways

- Environment variables configure containers at runtime
- Use .env files for environment-specific configuration
- Never hardcode secrets in images
- ARG is for build-time, ENV is for runtime
- Docker Compose supports variable substitution
- Use defaults with ${VAR:-default} syntax
- Separate configuration by environment
- Document all environment variables
- Use secrets management in production
- Validate required variables on startup

## Cleanup

```bash
docker compose down -v
docker rmi python-config
```

## Next Steps

Proceed to [Lab 10](../lab10/README.md) to learn about container logs and debugging!
