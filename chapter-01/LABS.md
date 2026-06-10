# Chapter 1 Labs: Docker Basics & Architecture

## Lab 1.1: Install Docker

**Objective:** Install Docker on your system and verify the installation.

**Time:** 30 minutes  
**Difficulty:** 🟢 Beginner

### Prerequisites
- Administrative privileges on your machine
- Internet connection

### Instructions

#### Step 1: Download Docker Desktop

**macOS:**
```bash
# Using Homebrew
brew install --cask docker

# Or download from https://www.docker.com/products/docker-desktop
```

**Windows:**
1. Download from https://www.docker.com/products/docker-desktop
2. Run the installer with WSL 2 backend
3. Restart when prompted

**Ubuntu:**
```bash
# Update package index
sudo apt-get update

# Install prerequisites
sudo apt-get install -y ca-certificates curl gnupg

# Add Docker's official GPG key
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Add repository
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Add user to docker group
sudo usermod -aG docker $USER
newgrp docker
```

#### Step 2: Start Docker Desktop (macOS/Windows)

```bash
# macOS
open /Applications/Docker.app

# Windows - check system tray for Docker icon
```

#### Step 3: Verify Installation

```bash
# Check Docker version
docker --version

# Expected output:
# Docker version 24.0.x, build xxxxxx

# Check Docker Compose version
docker compose version

# Expected output:
# Docker Compose version v2.x.x

# Test Docker
docker run hello-world

# Expected output:
# Hello from Docker!
# This message shows that your installation appears to be working correctly.
```

#### Step 4: Verify System Information

```bash
# View Docker system info
docker info

# Check for:
# - Server Version
# - Storage Driver
# - Kernel Version
# - Total Memory
```

### Verification Checklist

- [ ] Docker command works (`docker --version`)
- [ ] Docker Compose works (`docker compose version`)
- [ ] Hello-world container runs successfully
- [ ] Docker info shows system details

### Troubleshooting

| Issue | Solution |
|-------|----------|
| "Cannot connect to Docker daemon" | Start Docker Desktop or run `sudo systemctl start docker` |
| "Permission denied" | Add user to docker group: `sudo usermod -aG docker $USER` then logout/login |
| "Port already in use" | Stop conflicting service or use different port |

---

## Lab 1.2: Run Your First Containers

**Objective:** Run, inspect, and manage Docker containers.

**Time:** 45 minutes  
**Difficulty:** 🟢 Beginner

### Prerequisites
- Docker installed and running

### Instructions

#### Step 1: Run Your First Nginx Container

```bash
# Run nginx container
docker run -d --name first-nginx -p 8080:80 nginx:latest

# Parameters explained:
# -d: Run in detached mode (background)
# --name: Assign a name to the container
# -p 8080:80: Map host port 8080 to container port 80
# nginx:latest: The image to use

# Verify container is running
docker ps

# Expected output shows:
# CONTAINER ID  IMAGE         STATUS         PORTS                  NAMES
# xxxxxxxxxx    nginx:latest  Up 10 seconds  0.0.0.0:8080->80/tcp   first-nginx
```

#### Step 2: Access the Container

```bash
# Test the web server
curl http://localhost:8080

# Expected output: HTML content from nginx

# Or open in browser:
# http://localhost:8080
```

#### Step 3: Interact with the Container

```bash
# View logs
docker logs first-nginx

# View logs in real-time (follow mode)
docker logs -f first-nginx
# Press Ctrl+C to exit

# Execute commands inside container
docker exec first-nginx ls -la /usr/share/nginx/html

# Get interactive shell
docker exec -it first-nginx /bin/bash

# Inside container, run:
cat /etc/os-release
exit
```

#### Step 4: Container Lifecycle Operations

```bash
# Stop the container
docker stop first-nginx

# Verify it's stopped
docker ps          # Should not show first-nginx
docker ps -a       # Shows stopped containers

# Start it again
docker start first-nginx

# Verify it's running
docker ps

# Restart it
docker restart first-nginx

# Remove the container
docker stop first-nginx
docker rm first-nginx

# Or force remove (stop and remove)
docker rm -f first-nginx
```

#### Step 5: Run Multiple Containers

```bash
# Run Redis container
docker run -d --name redis-db -p 6379:6379 redis:latest

# Run Postgres with environment variable
docker run -d \
  --name postgres-db \
  -e POSTGRES_PASSWORD=mypassword \
  -p 5432:5432 \
  postgres:15

# Check running containers
docker ps

# Check resource usage
docker stats
# Press Ctrl+C to exit
```

#### Step 6: Clean Up

```bash
# Stop all containers
docker stop $(docker ps -q)

# Remove all stopped containers
docker container prune

# Remove specific containers
docker rm redis-db postgres-db

# Or force remove without stopping
docker rm -f redis-db postgres-db
```

### Verification Checklist

- [ ] Nginx container runs and responds on port 8080
- [ ] Can view container logs
- [ ] Can execute commands inside container
- [ ] Can start, stop, and remove containers
- [ ] Can run multiple containers simultaneously

### Lab Review Questions

1. What does the `-d` flag do in `docker run`?
2. How do you map ports between host and container?
3. What's the difference between `docker stop` and `docker kill`?
4. How do you get an interactive shell in a running container?

---

## Lab 1.3: Explore Docker Architecture

**Objective:** Understand Docker image layers, volumes, and networking basics.

**Time:** 60 minutes  
**Difficulty:** 🟢 Beginner

### Prerequisites
- Docker installed and running

### Instructions

#### Step 1: Inspect Images

```bash
# Pull an image
docker pull nginx:latest

# List images
docker images

# Inspect image details
docker inspect nginx:latest

# View image history (layers)
docker history nginx:latest

# Expected output shows layers like:
# IMAGE          CREATED        CREATED BY                                      SIZE
# <missing>      2 days ago     /bin/sh -c #(nop)  CMD ["nginx" "-g" "daemon…   0B
# <missing>      2 days ago     /bin/sh -c #(nop)  STOPSIGNAL SIGQUIT          0B
# <missing>      2 days ago     /bin/sh -c #(nop)  EXPOSE 80                    0B
# <missing>      2 days ago     /bin/sh -c #(nop) COPY file:... in /            1.2kB
# ... more layers
```

#### Step 2: Work with Volumes

```bash
# Create a named volume
docker volume create my-data

# List volumes
docker volume ls

# Inspect volume
docker volume inspect my-data

# Run container with volume
docker run -d \
  --name nginx-with-volume \
  -v my-data:/usr/share/nginx/html \
  -p 8080:80 \
  nginx

# Create a custom index.html in the volume
docker exec nginx-with-volume /bin/sh -c 'echo "<h1>Hello from Volume!</h1>" > /usr/share/nginx/html/index.html'

# Test
curl http://localhost:8080

# Remove container but keep volume
docker rm -f nginx-with-volume

# Run new container with same volume
docker run -d \
  --name nginx-with-volume-2 \
  -v my-data:/usr/share/nginx/html \
  -p 8080:80 \
  nginx

# Verify data persisted
curl http://localhost:8080

# Cleanup
docker rm -f nginx-with-volume-2
docker volume rm my-data
```

#### Step 3: Docker Networking

```bash
# List networks
docker network ls

# Inspect default bridge network
docker network inspect bridge

# Create custom network
docker network create my-network

# Run containers on custom network
docker run -d --name web --network my-network nginx
docker run -d --name app --network my-network alpine sleep 3600

# Test connectivity (from app to web)
docker exec app ping -c 3 web

# Expected: Packets transmitted and received

# Inspect network
docker network inspect my-network

# Cleanup
docker rm -f web app
docker network rm my-network
```

#### Step 4: System Maintenance

```bash
# View disk usage
docker system df

# Detailed view
docker system df -v

# Prune unused containers
docker container prune

# Prune unused images (unused = no tag, no container using)
docker image prune

# Prune unused volumes
docker volume prune

# Prune unused networks
docker network prune

# Prune everything (BE CAREFUL!)
docker system prune

# Prune everything including unused images
docker system prune -a
```

#### Step 5: Docker Info and Version

```bash
# System-wide information
docker info

# Look for:
# - Containers: running, paused, stopped
# - Images
# - Server version
# - Storage driver
# - Logging driver
# - Registry config

# Version information
docker version
```

### Verification Checklist

- [ ] Can view image layers with `docker history`
- [ ] Created and used a named volume
- [ ] Data persisted after container removal
- [ ] Created a custom network
- [ ] Containers can communicate over custom network
- [ ] Can view and clean up system resources

### Lab Review Questions

1. What are image layers and why are they important?
2. When should you use named volumes vs bind mounts?
3. What's the difference between the default bridge network and a custom network?
4. What does `docker system prune` do?

---

## Summary

You should now be able to:
- ✅ Install Docker on your system
- ✅ Run, stop, and remove containers
- ✅ Inspect containers and images
- ✅ Work with volumes for persistent data
- ✅ Create and use Docker networks
- ✅ Perform basic system maintenance

---

## Next Steps

1. Review any labs you had trouble with
2. Answer the [Interview Questions](./INTERVIEW.md)
3. Update your [CHECKLIST.md](../CHECKLIST.md)
4. Move to [Chapter 2](../chapter-02/)
