# Chapter 1 Interview Questions: Docker Basics & Architecture

## Basic Concepts

### Q1: What is Docker and why is it used?

**Answer:**

Docker is an open-source platform that automates the deployment, scaling, and management of applications using containerization.

**Key Purposes:**
1. **Consistency**: Same environment across dev, staging, production
2. **Portability**: Run anywhere Docker is installed
3. **Efficiency**: Lighter than VMs, faster startup
4. **Isolation**: Apps run independently without conflicts
5. **Scalability**: Easy to replicate and scale

**Example:**
```
Without Docker: "Works on my machine" problem
With Docker: Code, dependencies, and environment packaged together
```

---

### Q2: What is the difference between a container and a VM?

**Answer:**

| Aspect | Virtual Machine | Container |
|--------|----------------|-----------|
| **Architecture** | Full OS stack | Share host OS kernel |
| **Size** | GBs | MBs |
| **Startup** | Minutes | Seconds |
| **Performance** | Hardware virtualization overhead | Near-native |
| **Isolation** | Hardware-level | Process-level |
| **Density** | Tens per host | Hundreds per host |

**Key Difference:** VMs virtualize hardware; containers virtualize the OS.

---

### Q3: What are the main components of Docker architecture?

**Answer:**

| Component | Description |
|-----------|-------------|
| **Docker Client** | CLI tool that sends commands to daemon |
| **Docker Daemon** | Background service that manages containers |
| **Docker Images** | Read-only templates for creating containers |
| **Docker Containers** | Running instances of images |
| **Docker Registry** | Storage for images (Docker Hub, ECR, etc.) |
| **Container Runtime** | Executes containers (containerd, runc) |

**Data Flow:**
```
Client → Daemon → Runtime → Container
```

---

### Q4: Explain Docker's layered architecture.

**Answer:**

Docker images are built in layers:

1. **Base Layer**: OS foundation (Ubuntu, Alpine)
2. **Dependency Layer**: Runtime, libraries
3. **Application Layer**: Application code
4. **Container Layer**: Writable layer for runtime changes

**Benefits:**
- Reuse: Shared layers between images
- Efficiency: Only changed layers are rebuilt
- Caching: Layers are cached for faster builds

```
Image Layers (Read-only):
  Layer 3: Application Code
  Layer 2: Dependencies
  Layer 1: Base OS

Container Layer (Read-Write):
  Runtime changes
```

---

## Commands & Operations

### Q5: What is the difference between `docker run` and `docker start`?

**Answer:**

| Command | Purpose | Creates New Container? |
|---------|---------|----------------------|
| `docker run` | Creates and starts a new container | Yes |
| `docker start` | Starts an existing stopped container | No |

**Examples:**
```bash
# Creates new container
docker run --name myapp nginx

# Starts existing container
docker start myapp
```

---

### Q6: How do you run a container in the background?

**Answer:**

Use the `-d` (detach) flag:
```bash
docker run -d --name myapp -p 8080:80 nginx
```

**Common Options:**
- `-d`: Detached mode
- `-p`: Port mapping
- `--name`: Container name
- `-v`: Volume mount
- `-e`: Environment variable
- `--restart`: Restart policy

---

### Q7: How do you access a running container's shell?

**Answer:**

```bash
# Get interactive shell
docker exec -it <container> /bin/bash

# If bash not available, use sh
docker exec -it <container> /bin/sh

# Examples:
docker exec -it mynginx bash
docker exec -it myalpine sh
```

**Flags:**
- `-i`: Interactive (keep STDIN open)
- `-t`: TTY (allocate terminal)

---

### Q8: What is the difference between `docker stop` and `docker kill`?

**Answer:**

| Command | Signal | Grace Period | Use Case |
|---------|--------|--------------|----------|
| `docker stop` | SIGTERM → SIGKILL | 10 seconds | Graceful shutdown |
| `docker kill` | SIGKILL | None | Force immediate stop |

**Best Practice:** Use `docker stop` for graceful shutdown.

---

## Networking & Storage

### Q9: What are the default Docker networks?

**Answer:**

| Network | Purpose | Use Case |
|---------|---------|----------|
| **bridge** | Default, isolated | Single container |
| **host** | Uses host network | Performance-critical |
| **none** | No networking | Isolated containers |

**Custom networks:**
- Enable DNS-based container discovery
- Better isolation
- Recommended for multi-container apps

---

### Q10: What is the difference between a Docker volume and a bind mount?

**Answer:**

| Aspect | Volume | Bind Mount |
|--------|--------|------------|
| **Location** | Docker-managed | Host filesystem |
| **Creation** | `docker volume create` | Direct path |
| **Use Case** | Persistent data | Development/sync |
| **Portability** | Better | Host-specific |
| **Performance** | Good | Native |

**Examples:**
```bash
# Volume (managed by Docker)
docker run -v mydata:/app/data nginx

# Bind Mount (host path)
docker run -v /host/path:/app/data nginx
```

---

## Best Practices

### Q11: Should you use the `latest` tag in production?

**Answer:**

**No.** Reasons:
1. Reproducibility: `latest` changes over time
2. Version control: Can track specific versions
3. Rollback: Easy to revert to known version
4. Consistency: Same version across environments

**Best Practice:**
```bash
# Good
docker run nginx:1.25.3

# Avoid in production
docker run nginx:latest
```

---

### Q12: What are some Docker security best practices?

**Answer:**

1. **Run as non-root:**
   ```dockerfile
   USER 1000
   ```

2. **Use minimal base images:**
   ```dockerfile
   FROM alpine:latest  # 5MB vs Ubuntu 80MB
   ```

3. **Scan images for vulnerabilities:**
   ```bash
   docker scan myimage
   ```

4. **Don't store secrets in images:**
   - Use environment variables or secrets

5. **Set resource limits:**
   ```bash
   docker run -m 512m --cpus=1.5 nginx
   ```

---

## Scenario-Based Questions

### Q13: A container keeps restarting. How do you debug?

**Answer:**

**Steps:**
1. Check logs:
   ```bash
   docker logs <container>
   docker logs --tail 100 <container>
   ```

2. Check exit code:
   ```bash
   docker ps -a
   docker inspect <container> --format='{{.State.ExitCode}}'
   ```

3. Run interactively:
   ```bash
   docker run -it --entrypoint /bin/bash <image>
   ```

4. Check resource limits:
   ```bash
   docker stats <container>
   ```

---

### Q14: How do you copy files between host and container?

**Answer:**

```bash
# Host to Container
docker cp /host/path/file.txt container:/container/path/

# Container to Host
docker cp container:/container/path/file.txt /host/path/

# Example
docker cp index.html web:/usr/share/nginx/html/
docker cp web:/etc/nginx/nginx.conf ./nginx.conf
```

---

### Q15: Container exit code 137 means what?

**Answer:**

Exit code 137 = 128 + 9 = SIGKILL (signal 9)

**Common Causes:**
1. **Out of Memory (OOM)**: Container exceeded memory limit
2. **Force kill**: `docker kill` or kill -9

**Investigation:**
```bash
docker inspect <container> --format='{{.State.OOMKilled}}'
docker inspect <container> --format='{{.State.Error}}'
docker logs <container>
```

---

## Quick Reference

### Common Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | General error |
| 125 | Docker daemon error |
| 126 | Command cannot be invoked |
| 127 | Command not found |
| 137 (128+9) | SIGKILL (OOM or force kill) |
| 143 (128+15) | SIGTERM |

### Docker vs Podman

| Aspect | Docker | Podman |
|--------|--------|--------|
| **Daemon** | Required | Daemonless |
| **Root** | Often required | Rootless by default |
| **CLI** | docker | podman (docker-compatible) |
| **Kubernetes** | Needs conversion | Native pod support |

---

## Study Tips

- Practice commands hands-on
- Understand the architecture diagram
- Know when to use volumes vs bind mounts
- Remember: "Containers are ephemeral, data is not"
- Understand layer caching for efficient builds
