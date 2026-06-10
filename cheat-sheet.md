# Docker Command Cheat Sheet

> Quick reference for Docker commands and concepts

---

## 🚀 Quick Start Commands

```bash
# Run your first container
docker run hello-world

# Run a web server
docker run -d -p 8080:80 --name web nginx

# Access it
curl http://localhost:8080

# Stop and remove
docker stop web && docker rm web
```

---

## 📦 Image Commands

### Pull & List
```bash
docker pull nginx:latest           # Pull from registry
docker images                      # List local images
docker images -q                   # List IDs only
docker image ls -f dangling=true   # Show dangling images
```

### Build
```bash
docker build -t myapp:1.0 .        # Build with tag
docker build -f Dockerfile.prod .  # Custom Dockerfile
docker build --no-cache -t myapp . # Skip cache
docker build --target prod -t myapp . # Multi-stage target
```

### Manage
```bash
docker rmi nginx:latest            # Remove image
docker image prune                 # Remove unused
docker image prune -a              # Remove all unused
docker tag myapp:1.0 myapp:latest  # Tag image
docker save -o myapp.tar myapp:1.0 # Export to tar
docker load -i myapp.tar           # Import from tar
```

### Inspect
```bash
docker inspect nginx:latest        # Image details
docker history nginx:latest        # Layer history
docker image ls --format "table {{.Repository}}\t{{.Size}}"
```

---

## 🐳 Container Commands

### Run
```bash
# Basic
docker run nginx
docker run -d nginx                # Detached
docker run -it nginx bash          # Interactive
docker run --rm nginx              # Auto-remove
docker run --name web nginx        # Named container

# Ports
docker run -p 8080:80 nginx        # Map port
docker run -p 80 nginx             # Random host port
docker run -p 127.0.0.1:8080:80 nginx  # Localhost only

# Volumes
docker run -v /host/data:/data nginx
docker run -v myvol:/data nginx    # Named volume
docker run -v $(pwd):/app:ro nginx # Read-only bind

# Environment
docker run -e DB_HOST=db nginx
docker run --env-file .env nginx

# Resources
docker run -m 512m --cpus=1.5 nginx
docker run --memory-swap=1g nginx

# Restart
docker run --restart unless-stopped nginx
docker run --restart on-failure:5 nginx

# Health
docker run --health-cmd="curl -f http://localhost/ || exit 1" \
           --health-interval=30s \
           --health-retries=3 nginx
```

### Lifecycle
```bash
docker create --name web nginx     # Create only
docker start web                   # Start container
docker stop web                    # Stop gracefully
docker stop -t 30 web              # Stop with timeout
docker kill web                    # Kill immediately
docker restart web                 # Restart
docker pause web                   # Pause
docker unpause web                 # Unpause
docker wait web                    # Wait for exit
```

### List & Status
```bash
docker ps                          # Running containers
docker ps -a                       # All containers
docker ps -q                       # IDs only
docker ps -l                       # Last created
docker ps -s                       # With size
docker ps -f status=exited         # Filter by status
```

### Manage
```bash
docker rm web                      # Remove container
docker rm -f web                   # Force remove
docker rm $(docker ps -aq)         # Remove all
docker container prune             # Remove stopped
docker rename old new              # Rename container
```

### Execute
```bash
docker exec -it web bash           # Interactive shell
docker exec web ls -la             # Single command
docker exec -u 1000 -it web sh     # As different user
docker exec -e VAR=value web env   # With env vars
```

### Logs & Monitoring
```bash
docker logs web                    # Show logs
docker logs -f web                 # Follow logs
docker logs --tail 100 web         # Last 100 lines
docker logs --since 10m web        # Since time
docker logs -t web                 # With timestamps
docker logs --details web          # With details

docker stats                       # Live stats (all)
docker stats web                   # Single container
docker stats --no-stream           # One shot
docker stats --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}"

docker top web                     # Show processes
docker inspect web                 # Full details
docker inspect --format='{{.State.Status}}' web
```

### Copy Files
```bash
docker cp web:/etc/nginx/nginx.conf ./   # Container to host
docker cp ./index.html web:/usr/share/nginx/html/  # Host to container
```

---

## 🌐 Network Commands

```bash
# List networks
docker network ls

# Create network
docker network create mynet
docker network create --driver bridge --subnet 172.20.0.0/16 mynet

# Inspect
docker network inspect mynet

# Connect container
docker network connect mynet web
docker network disconnect mynet web

# Run with network
docker run --network mynet nginx
docker run --network host nginx
docker run --network none nginx

# Remove
docker network rm mynet
docker network prune
```

---

## 💾 Volume Commands

```bash
# Create
docker volume create myvol
docker volume create --driver local --opt type=nfs mynfs

# List
docker volume ls
docker volume ls -f dangling=true

# Inspect
docker volume inspect myvol

# Remove
docker volume rm myvol
docker volume prune

# Backup
docker run --rm -v myvol:/data -v $(pwd):/backup alpine tar cvf /backup/backup.tar /data

# Restore
docker run --rm -v myvol:/data -v $(pwd):/backup alpine tar xvf /backup/backup.tar -C /
```

---

## 🔧 System Commands

```bash
# Info
docker info
docker version
docker system df                       # Disk usage
docker system df -v                    # Verbose
docker system events                   # Real-time events
docker system info

# Cleanup
docker system prune                    # Remove unused data
docker system prune -a                 # Remove all unused
docker system prune --volumes          # Include volumes
docker container prune                 # Stopped containers
docker image prune                     # Unused images
docker volume prune                    # Unused volumes
docker network prune                   # Unused networks

# Login
docker login
docker login registry.example.com
docker logout
```

---

## 🐙 Docker Compose

```bash
# Start
docker compose up                      # Start all
docker compose up -d                   # Detached
docker compose up --build              # Rebuild first
docker compose up --no-deps web        # Skip dependencies

# Stop
docker compose down                    # Stop and remove
docker compose down -v                 # Also remove volumes
docker compose stop                    # Stop only
docker compose rm                      # Remove stopped

# Manage
docker compose ps                      # List services
docker compose logs                    # View logs
docker compose logs -f web             # Follow service logs
docker compose exec web bash           # Execute command
docker compose run --rm web npm test   # One-off command
docker compose restart                 # Restart all
docker compose pull                    # Update images

# Config
docker compose config                  # Validate compose file
docker compose config --services       # List services
docker compose config --volumes        # List volumes
```

---

## ⚙️ Dockerfile Reference

```dockerfile
# Base image
FROM node:18-alpine

# Metadata
LABEL maintainer="user@example.com"

# Work directory
WORKDIR /app

# Copy files
COPY package*.json ./
COPY . .
ADD https://example.com/file.tar.gz /app/

# Run commands
RUN npm install
RUN apt-get update && apt-get install -y curl && rm -rf /var/lib/apt/lists/*

# Environment
ENV NODE_ENV=production
ENV PORT=3000

# Arguments
ARG VERSION=1.0
ENV APP_VERSION=$VERSION

# User
RUN useradd -m appuser
USER appuser

# Expose port
EXPOSE 3000

# Volume
VOLUME ["/data"]

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:3000/health || exit 1

# Default command
CMD ["node", "server.js"]

# Entrypoint
ENTRYPOINT ["python", "app.py"]
CMD ["--port", "8080"]
```

---

## 🏗️ Multi-Stage Build Example

```dockerfile
# Build stage
FROM golang:1.21 AS builder
WORKDIR /app
COPY . .
RUN go build -o myapp

# Production stage
FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /root/
COPY --from=builder /app/myapp .
CMD ["./myapp"]
```

Build: `docker build -t myapp:latest .`

---

## 📝 .dockerignore Template

```
# Git
.git
.gitignore

# Node
node_modules
npm-debug.log
yarn-error.log

# Python
__pycache__
*.pyc
*.pyo
*.pyd
.Python
env
venv
*.egg-info

# IDE
.vscode
.idea
*.swp
*.swo
*~

# OS
.DS_Store
Thumbs.db

# Testing
test
tests
*.test.js
coverage
.nyc_output

# Documentation
*.md
docs

# Build artifacts
dist
build
target

# Environment
.env
.env.local
.env.*.local

# Docker
Dockerfile*
docker-compose*
.dockerignore
```

---

## 🔍 Debugging Commands

```bash
# Container not starting
docker logs <container>
docker inspect --format='{{.State}}' <container>
docker inspect --format='{{.State.ExitCode}}' <container>

# Enter debugging
docker run --rm -it --entrypoint /bin/sh <image>
docker exec -it <container> /bin/sh

# Check network
docker network inspect <network>
docker exec <container> ping <other>
docker exec <container> nslookup <service>
docker exec <container> netstat -tlnp

# Check resources
docker stats <container>
docker inspect --format='{{.HostConfig}}' <container>
docker system df -v

# View events
docker events --since 1h
docker events --filter container=<name>

# Copy files for debugging
docker cp <container>:/path/to/file ./file
```

---

## 🎓 Common Patterns

### Development with Live Reload
```bash
docker run -it --rm \
  -v $(pwd):/app \
  -w /app \
  -p 3000:3000 \
  node:18 npm run dev
```

### Database with Persistent Data
```bash
docker volume create pgdata
docker run -d \
  --name postgres \
  -v pgdata:/var/lib/postgresql/data \
  -e POSTGRES_PASSWORD=secret \
  postgres:15
```

### Cleanup Everything
```bash
docker stop $(docker ps -aq)
docker rm $(docker ps -aq)
docker volume rm $(docker volume ls -q)
docker network prune -f
```

---

## 📋 Exit Codes Quick Reference

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | General error |
| 125 | Docker daemon error |
| 126 | Command cannot be invoked |
| 127 | Command not found |
| 137 (128+9) | SIGKILL (OOM or force kill) |
| 143 (128+15) | SIGTERM |
| 130 | Ctrl+C (SIGINT) |

---

## 🔗 Quick Links

- [Docker Documentation](https://docs.docker.com/)
- [Dockerfile Reference](https://docs.docker.com/engine/reference/builder/)
- [Docker CLI Reference](https://docs.docker.com/engine/reference/commandline/docker/)
- [Compose File Reference](https://docs.docker.com/compose/compose-file/)

---

<div align="center">

**[⬆ Back to Top](#docker-command-cheat-sheet)**

</div>
