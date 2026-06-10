# Chapter 1: Docker Basics & Architecture

## 📚 Learning Objectives

By the end of this chapter, you will:
- Understand containerization concepts and benefits
- Learn Docker architecture and core components
- Install and configure Docker on your system
- Run your first container
- Understand the difference between containers and VMs
- Master basic Docker commands

**Prerequisites:** Basic Linux/command line knowledge  
**Estimated Time:** 2 days  
**Labs:** 3 hands-on exercises

---

## 🎯 What is Containerization?

Containerization is a lightweight form of virtualization that packages an application and its dependencies together in a container, ensuring it runs consistently across different environments.

### Traditional Deployment vs Containerization

```
Traditional Deployment:
┌─────────────────────────────────────────────┐
│  Server                                     │
│  ┌───────────────────────────────────────┐ │
│  │  App A + Dependencies                 │ │
│  │  - Needs Python 3.8                   │ │
│  │  - Needs libssl 1.1                   │ │
│  └───────────────────────────────────────┘ │
│  ┌───────────────────────────────────────┐ │
│  │  App B + Dependencies                 │ │
│  │  - Needs Python 3.9                   │ │
│  │  - Needs libssl 1.2                   │ │
│  └───────────────────────────────────────┘ │
│  ┌───────────────────────────────────────┐ │
│  │  App C + Dependencies                 │ │
│  │  - Needs Node 16                      │ │
│  └───────────────────────────────────────┘ │
│                                            │
│  ❌ Dependency conflicts                   │
│  ❌ "Works on my machine" issues          │
│  ❌ Hard to reproduce environments         │
│  ❌ Manual setup required                  │
└─────────────────────────────────────────────┘

Containerized Deployment:
┌─────────────────────────────────────────────┐
│  Docker Host                                │
│  ┌───────────────────────────────────────┐ │
│  │ ┌─────────┐ ┌─────────┐ ┌─────────┐ │ │
│  │ │ App A   │ │ App B   │ │ App C   │ │ │
│  │ │Container│ │Container│ │Container│ │ │
│  │ │ Python  │ │ Python  │ │ Node    │ │ │
│  │ │ 3.8     │ │ 3.9     │ │ 16      │ │ │
│  │ └─────────┘ └─────────┘ └─────────┘ │ │
│  │                                          │
│  │  Each container is isolated            │ │
│  │  with its own filesystem               │ │
│  └───────────────────────────────────────┘ │
│                                            │
│  ✅ No dependency conflicts                │
│  ✅ Consistent across environments         │
│  ✅ Easy to reproduce                      │
│  ✅ Automated setup                        │
└─────────────────────────────────────────────┘
```

### Benefits of Containerization

| Benefit | Description |
|---------|-------------|
| **Consistency** | Same behavior across dev, staging, and production |
| **Isolation** | Apps run independently without conflicts |
| **Efficiency** | Share OS kernel, lighter than VMs |
| **Portability** | Run anywhere Docker is installed |
| **Scalability** | Easy to replicate and scale |
| **Version Control** | Track image versions like code |

---

## 🏗️ Containers vs Virtual Machines

### Architecture Comparison

```
Virtual Machines:
┌─────────────────────────────────────────────────────┐
│  Host Operating System                              │
│  ┌───────────────────────────────────────────────┐ │
│  │  Hypervisor (VMware, VirtualBox, KVM)         │ │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐      │ │
│  │  │  VM 1    │ │  VM 2    │ │  VM 3    │      │ │
│  │  │  ┌────┐  │ │  ┌────┐  │ │  ┌────┐  │      │ │
│  │  │  │OS  │  │ │  │OS  │  │ │  │OS  │  │      │ │
│  │  │  │+App│  │ │  │+App│  │ │  │+App│  │      │ │
│  │  │  └────┘  │ │  └────┘  │ │  └────┘  │      │ │
│  │  └──────────┘ └──────────┘ └──────────┘      │ │
│  │                                               │ │
│  │  Each VM needs a full OS (GBs of memory)     │ │
│  └───────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────┘

Containers:
┌─────────────────────────────────────────────────────┐
│  Host Operating System                              │
│  ┌───────────────────────────────────────────────┐ │
│  │  Docker Engine / Container Runtime            │ │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐      │ │
│  │  │Container │ │Container │ │Container │      │ │
│  │  │   1      │ │   2      │ │   3      │      │ │
│  │  │ App +    │ │ App +    │ │ App +    │      │ │
│  │  │ Bin/Libs │ │ Bin/Libs │ │ Bin/Libs │      │ │
│  │  └──────────┘ └──────────┘ └──────────┘      │ │
│  │                                               │ │
│  │  Share host OS kernel (MBs of memory)        │ │
│  └───────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────┘
```

### Detailed Comparison

| Aspect | Virtual Machines | Containers |
|--------|-----------------|------------|
| **OS** | Each VM has its own OS | Share host OS kernel |
| **Size** | Gigabytes | Megabytes |
| **Startup** | Minutes | Seconds |
| **Performance** | Hardware virtualization overhead | Near-native performance |
| **Isolation** | Strong (hardware-level) | Good (process-level) |
| **Density** | Tens per host | Hundreds per host |
| **Use Case** | Different OS requirements | Same OS, different apps |

---

## 🐳 Docker Architecture

### Core Components

```
┌─────────────────────────────────────────────────────────────┐
│                    Docker Architecture                       │
│                                                              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              Docker Daemon (dockerd)                  │  │
│  │                       │                               │  │
│  │         ┌─────────────┼─────────────┐                 │  │
│  │         ▼             ▼             ▼                 │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐           │  │
│  │  │  Images  │  │Containers│  │  Volumes │           │  │
│  │  └──────────┘  └──────────┘  └──────────┘           │  │
│  │         │                                    │      │  │
│  │         ▼                                    ▼      │  │
│  │  ┌────────────────────────────────────────────────┐ │  │
│  │  │         Container Runtime (containerd)         │ │  │
│  │  │  - Image management                            │ │  │
│  │  │  - Container execution                         │ │  │
│  │  │  - Storage management                          │ │  │
│  │  └────────────────────────────────────────────────┘ │  │
│  │                      │                               │  │
│  │                      ▼                               │  │
│  │  ┌────────────────────────────────────────────────┐  │  │
│  │  │   Linux Kernel (cgroups, namespaces)           │  │  │
│  │  └────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────┘  │
│                              ▲                               │
│                    (HTTP/Unix Socket)                        │
│                              │                               │
│  ┌───────────────────────────┴───────────────────────────┐   │
│  │              Docker Client (docker CLI)               │   │
│  └───────────────────────────────────────────────────────┘   │
│                              │                               │
└──────────────────────────────┼───────────────────────────────┘
                               │
                          User Input
```

### Component Descriptions

#### 1. Docker Daemon (dockerd)
The background service that manages Docker objects:
- Listens for Docker API requests
- Manages images, containers, networks, volumes
- Communicates with container runtime

#### 2. Docker Client (docker CLI)
The command-line interface users interact with:
- Sends commands to dockerd via API
- Can connect to remote Docker daemons
- Supports command grouping (docker container ls)

#### 3. Container Runtime
The low-level component that runs containers:
- **containerd**: Industry-standard runtime (Docker uses this)
- **runc**: Low-level runtime that creates containers
- Handles actual container execution

#### 4. Docker Registries
Storage for Docker images:
- **Docker Hub**: Public registry (docker.io)
- **Private registries**: ECR, GCR, ACR, Harbor
- Image tagging and versioning

---

## 🔄 Docker Workflow

### The Container Lifecycle

```
┌─────────────────────────────────────────────────────┐
│              Docker Container Lifecycle             │
│                                                     │
│   ┌──────────┐    docker run     ┌───────────┐     │
│   │  Image   │ ─────────────────►│  Created  │     │
│   │  (local  │    or create      │           │     │
│   │  or pull)│                   │           │     │
│   └──────────┘                   └─────┬─────┘     │
│                                        │           │
│                              docker start│         │
│                                        │           │
│                                        ▼           │
│                                ┌───────────┐       │
│                           ┌────│  Running  │────┐  │
│                           │    │           │    │  │
│              docker stop  │    └─────┬─────┘    │  │
│              or kill      │          │          │  │
│                           │          │ docker   │  │
│                           ▼          │ pause    │  │
│                       ┌───────────┐  │          │  │
│                  ┌────│  Exited  │◄─┘          │  │
│                  │    │ (Stopped)│               │  │
│   docker start   │    └─────┬─────┘  docker     │  │
│                  │          │       unpause    │  │
│                  │          │          │        │  │
│                  │          ▼          ▼        │  │
│                  │       ┌───────────┐          │  │
│                  └──────►│  Paused   │◄─────────┘  │
│                          └───────────┘             │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 🛠️ Installing Docker

### macOS (Docker Desktop)

```bash
# Option 1: Download from website
curl -O https://desktop.docker.com/mac/main/amd64/Docker.dmg
open Docker.dmg

# Option 2: Homebrew
brew install --cask docker

# Start Docker Desktop
open /Applications/Docker.app
```

### Linux (Ubuntu/Debian)

```bash
# Update package index
sudo apt-get update

# Install prerequisites
sudo apt-get install ca-certificates curl gnupg

# Add Docker GPG key
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Add Docker repository
echo \
  "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker Engine
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Add user to docker group (logout required after)
sudo usermod -aG docker $USER
```

### Windows (Docker Desktop)

Download and install from: https://docs.docker.com/desktop/install/windows-install/

Requires WSL 2 backend on Windows 10/11.

---

## 📝 Basic Docker Commands

### Image Commands

```bash
# Pull an image from registry
docker pull nginx:latest

# List local images
docker images
docker image ls

# Remove an image
docker rmi nginx:latest
docker image rm nginx:latest

# Build an image
docker build -t myapp:1.0 .

# Tag an image
docker tag myapp:1.0 myapp:latest

# Push to registry
docker push myapp:1.0

# Inspect image details
docker inspect nginx:latest

# View image history (layers)
docker history nginx:latest
```

### Container Commands

```bash
# Run a container
docker run -d --name mynginx -p 8080:80 nginx

# List running containers
docker ps
docker container ls

# List all containers (including stopped)
docker ps -a
docker container ls -a

# Stop a container
docker stop mynginx
docker container stop mynginx

# Start a stopped container
docker start mynginx

# Restart a container
docker restart mynginx

# Remove a container
docker rm mynginx
docker container rm mynginx

# Force remove (stop and remove)
docker rm -f mynginx

# Execute command in running container
docker exec -it mynginx /bin/bash

# View container logs
docker logs mynginx
docker logs -f mynginx  # Follow mode

# View resource usage
docker stats

# Inspect container
docker inspect mynginx
```

### System Commands

```bash
# Show Docker system info
docker info

# Show disk usage
docker system df

# Clean up unused data
docker system prune

# Remove stopped containers
docker container prune

# Remove unused images
docker image prune

# Remove unused volumes
docker volume prune

# Remove unused networks
docker network prune

# Remove everything unused
docker system prune -a --volumes
```

---

## 🎨 Docker Command Syntax

### Old vs New Syntax

```bash
# Old syntax (still works)
docker run nginx
docker ps
docker rm mycontainer

# New syntax (recommended)
docker container run nginx
docker container ls
docker container rm mycontainer

# Similar patterns for other objects
docker image pull nginx
docker network create mynet
docker volume create myvol
```

### Common Options Reference

| Option | Description | Example |
|--------|-------------|---------|
| `-d, --detach` | Run in background | `docker run -d nginx` |
| `-p, --publish` | Port mapping | `docker run -p 8080:80 nginx` |
| `--name` | Assign name | `docker run --name web nginx` |
| `-e, --env` | Set environment variable | `docker run -e DB_HOST=db app` |
| `-v, --volume` | Mount volume | `docker run -v /data:/app/data app` |
| `-i, --interactive` | Keep STDIN open | `docker run -it ubuntu bash` |
| `-t, --tty` | Allocate pseudo-TTY | `docker run -it ubuntu bash` |
| `--rm` | Auto-remove on stop | `docker run --rm hello-world` |
| `--network` | Connect to network | `docker run --network mynet app` |
| `--restart` | Restart policy | `docker run --restart unless-stopped app` |

---

## 📊 First Container Example

### Running Nginx

```bash
# 1. Pull and run nginx
docker run -d \
  --name mynginx \
  -p 8080:80 \
  --restart unless-stopped \
  nginx

# 2. Verify it's running
docker ps

# 3. Access the website
curl http://localhost:8080

# 4. View logs
docker logs -f mynginx

# 5. Stop the container
docker stop mynginx

# 6. Remove the container
docker rm mynginx
```

### Interactive Ubuntu Container

```bash
# Start interactive shell
docker run -it --name myubuntu ubuntu:22.04

# Inside container:
apt-get update
apt-get install curl
exit

# Container is now stopped
docker ps -a | grep myubuntu

# Start again with shell
docker start -ai myubuntu

# Or exec into running container
docker exec -it myubuntu bash
```

---

## 🔍 Understanding Images and Layers

### Image Layering Concept

```
┌─────────────────────────────────────────┐
│  Container Layer (Read-Write)           │  <-- Changes here (your app data)
│  ┌─────────────────────────────────────┐│
│  │  Layer 4: Application Code          ││  <-- Added by your Dockerfile
│  │  COPY . /app                        ││
│  ├─────────────────────────────────────┤│
│  │  Layer 3: Dependencies              ││  <-- Added by your Dockerfile
│  │  RUN pip install -r requirements.txt││
│  ├─────────────────────────────────────┤│
│  │  Layer 2: Ubuntu Base (Runtime)    ││  <-- From ubuntu:22.04
│  │  FROM ubuntu:22.04                  ││
│  ├─────────────────────────────────────┤│
│  │  Layer 1: Ubuntu Base (OS)          ││  <-- Shared base layer
│  └─────────────────────────────────────┘│
└─────────────────────────────────────────┘
         Each layer is immutable
```

### Layer Sharing

```
App A Image:        App B Image:
┌─────────────┐     ┌─────────────┐
│ App A Code  │     │ App B Code  │  (Different)
├─────────────┤     ├─────────────┤
│ Python 3.9  │     │ Python 3.9  │  (Shared!)
├─────────────┤     ├─────────────┤
│ Ubuntu 22   │     │ Ubuntu 22   │  (Shared!)
└─────────────┘     └─────────────┘

Storage saved by sharing common layers!
```

---

## 🎨 Best Practices

### Security
- Run containers as non-root user
- Use minimal base images (alpine, distroless)
- Scan images for vulnerabilities
- Don't store secrets in images

### Performance
- Use multi-stage builds to reduce image size
- Leverage build cache effectively
- Use .dockerignore to exclude unnecessary files
- Optimize layer ordering (frequently changing layers last)

### Operations
- Use specific image tags, not `latest`
- Set resource limits (memory, CPU)
- Use health checks
- Implement proper logging
- Clean up unused resources regularly

---

## 📖 Key Takeaways

1. **Containers vs VMs:** Containers share the host OS kernel, making them lighter and faster than VMs
2. **Docker Components:** Client, Daemon, Runtime, and Registries work together
3. **Images:** Immutable templates with layered architecture for efficiency
4. **Containers:** Running instances of images with an additional writable layer
5. **Basic Workflow:** pull → run → exec → stop → rm
6. **Command Syntax:** Use `docker <object> <action>` format (e.g., `docker container ls`)

---

## 🔗 Next Steps

1. Review the concepts above
2. Complete [Lab 1.1](./LABS.md) - Install Docker
3. Complete [Lab 1.2](./LABS.md) - Run Your First Containers
4. Complete [Lab 1.3](./LABS.md) - Explore Docker Architecture
5. Review [Interview Questions](./INTERVIEW.md)
6. Update [CHECKLIST.md](../CHECKLIST.md)

**Next Chapter:** [Chapter 2: Images & Dockerfiles](../chapter-02/)

---

## 📚 Additional Resources

- [Docker Documentation](https://docs.docker.com/)
- [Dockerfile Reference](https://docs.docker.com/engine/reference/builder/)
- [Docker CLI Reference](https://docs.docker.com/engine/reference/commandline/cli/)
- [Containerd Documentation](https://containerd.io/)
