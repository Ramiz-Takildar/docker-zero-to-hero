# Chapter 2: Images & Dockerfiles

## 📚 Learning Objectives

By the end of this chapter, you will:
- Understand Dockerfile instructions and best practices
- Build custom Docker images
- Optimize image size with layer caching
- Use multi-stage builds
- Understand base images and their differences

**Prerequisites:** Chapter 1 completed  
**Estimated Time:** 3 days  
**Labs:** 3 hands-on exercises

---

## 🎯 What is a Dockerfile?

A Dockerfile is a text file containing instructions to build a Docker image. It defines the base image, dependencies, application code, and configuration.

```
Dockerfile → docker build → Image → docker run → Container
```

---

## 📋 Dockerfile Instructions

### Core Instructions

| Instruction | Purpose | Example |
|-------------|---------|---------|
| **FROM** | Base image | `FROM node:18-alpine` |
| **RUN** | Execute command | `RUN apt-get update` |
| **COPY** | Copy files from host | `COPY . /app` |
| **ADD** | Copy + extract/URL | `ADD https://... /file` |
| **WORKDIR** | Set working directory | `WORKDIR /app` |
| **ENV** | Environment variable | `ENV NODE_ENV=production` |
| **EXPOSE** | Document port | `EXPOSE 3000` |
| **CMD** | Default command | `CMD ["node", "server.js"]` |
| **ENTRYPOINT** | Fixed command | `ENTRYPOINT ["python"]` |
| **USER** | Run as user | `USER 1000` |

### FROM - Base Image

```dockerfile
# Official minimal images
FROM alpine:latest          # ~5MB
FROM scratch               # Empty image (0 bytes)

# Language-specific
FROM node:18-alpine        # Node.js + Alpine
FROM python:3.11-slim      # Python minimal
FROM openjdk:17-jre-alpine # Java runtime

# Full OS
FROM ubuntu:22.04
FROM debian:bullseye-slim
```

### RUN - Execute Commands

```dockerfile
# Layer 1: Update packages
RUN apt-get update && apt-get install -y \
    curl \
    vim \
    && rm -rf /var/lib/apt/lists/*

# Best practice: Combine commands to reduce layers
# Chain with && and clean up in same layer
```

### COPY vs ADD

```dockerfile
# COPY is preferred for local files
COPY package.json /app/
COPY . /app/

# ADD can extract archives and use URLs
ADD https://example.com/file.tar.gz /app/
ADD archive.tar.gz /app/  # Auto-extracts
```

**Best Practice:** Use COPY unless you specifically need ADD's features.

### CMD vs ENTRYPOINT

```dockerfile
# CMD - Default arguments (overrideable)
CMD ["node", "server.js"]
# Can override: docker run myimage npm start

# ENTRYPOINT - Fixed executable
ENTRYPOINT ["python"]
CMD ["app.py"]
# docker run myimage script.py (replaces CMD)
# docker run myimage (runs app.py)

# Combined pattern
ENTRYPOINT ["python", "app.py"]
# Always runs python app.py
```

---

## 🏗️ Complete Dockerfile Example

### Node.js Application

```dockerfile
# Stage 1: Dependencies
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

# Stage 2: Production
FROM node:18-alpine
WORKDIR /app

# Create non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

# Copy from builder
COPY --from=builder --chown=nodejs:nodejs /app/node_modules ./node_modules
COPY --chown=nodejs:nodejs . .

USER nodejs
EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=3s \
    CMD curl -f http://localhost:3000/health || exit 1

CMD ["node", "server.js"]
```

### Python Application

```dockerfile
FROM python:3.11-slim

# Prevent Python from writing pyc files
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY . .

# Non-root user
RUN useradd -m appuser && chown -R appuser:appuser /app
USER appuser

EXPOSE 8000

CMD ["gunicorn", "-b", "0.0.0.0:8000", "app:app"]
```

---

## 📊 Multi-Stage Builds

### Why Multi-Stage?

```dockerfile
# ❌ Single stage (1.2 GB)
FROM golang:1.21
WORKDIR /app
COPY . .
RUN go build -o myapp
CMD ["./myapp"]

# ✅ Multi-stage (15 MB)
FROM golang:1.21 AS builder
WORKDIR /app
COPY . .
RUN go build -o myapp

FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /root/
COPY --from=builder /app/myapp .
CMD ["./myapp"]
```

### Benefits

1. **Smaller images**: Only runtime artifacts
2. **Security**: No build tools in production
3. **Separation**: Build-time vs runtime dependencies

---

## ⚡ Layer Caching

### How Layer Caching Works

```dockerfile
FROM node:18

# Layer 1: Dependencies (cached if package.json doesn't change)
COPY package*.json ./
RUN npm install

# Layer 2: Application (changes frequently)
COPY . .
```

### Cache Optimization Rules

1. **Put frequently changing layers last**
   ```dockerfile
   COPY package.json ./   # Rarely changes
   RUN npm install
   COPY . .               # Changes often - last!
   ```

2. **Only copy what you need**
   ```dockerfile
   COPY package*.json ./  # Only package files first
   RUN npm install
   COPY src/ ./src/       # Only source code
   ```

3. **Use .dockerignore**
   ```
   node_modules
   .git
   .env
   *.md
   .vscode
   ```

---

## 🎨 Best Practices

### 1. Use Specific Tags

```dockerfile
# Good
FROM node:18.17.0-alpine

# Avoid
FROM node:latest
```

### 2. Minimize Layers

```dockerfile
# Bad - 3 layers
RUN apt-get update
RUN apt-get install -y curl
RUN apt-get install -y vim

# Good - 1 layer
RUN apt-get update && apt-get install -y \
    curl \
    vim \
    && rm -rf /var/lib/apt/lists/*
```

### 3. Run as Non-Root

```dockerfile
# Create user
RUN groupadd -r appgroup && useradd -r -g appgroup appuser
USER appuser
```

### 4. Use Minimal Base Images

| Image | Size | Use Case |
|-------|------|----------|
| alpine | ~5MB | General purpose |
| distroless | ~20MB | Security-critical |
| scratch | 0MB | Go/Rust binaries |
| slim | ~40MB | Python apps |
| full | ~100MB | Complex dependencies |

### 5. Leverage BuildKit

```bash
# Enable BuildKit
export DOCKER_BUILDKIT=1

# Build with cache from previous builds
docker build \
  --cache-from myapp:latest \
  -t myapp:latest .
```

---

## 🔧 Building Images

### Basic Build

```bash
# Build from Dockerfile in current directory
docker build -t myapp:1.0 .

# Build with specific Dockerfile
docker build -f Dockerfile.prod -t myapp:prod .

# Build with arguments
docker build --build-arg NODE_ENV=production -t myapp .
```

### Inspecting Images

```bash
# List images
docker images

# Image details
docker inspect myapp:1.0

# Image history (layers)
docker history myapp:1.0 --no-trunc

# Image size analysis
dive myapp:1.0  # Requires dive tool
```

### Dockerfile Arguments

```dockerfile
# Define ARG
ARG NODE_VERSION=18
FROM node:${NODE_VERSION}-alpine
ARG APP_ENV=production
ENV NODE_ENV=${APP_ENV}
```

```bash
# Override during build
docker build --build-arg NODE_VERSION=20 --build-arg APP_ENV=dev -t myapp .
```

---

## 📖 Key Takeaways

1. **Dockerfile** is a recipe for building images
2. **Instructions execute top-to-bottom**, creating layers
3. **Multi-stage builds** create smaller, more secure images
4. **Order matters** for effective layer caching
5. **Use minimal base images** to reduce size and attack surface
6. **Run as non-root** for security
7. **Use .dockerignore** to exclude unnecessary files

---

## 🔗 Next Steps

1. Review the concepts above
2. Complete [Lab 2.1](./LABS.md) - First Dockerfile
3. Complete [Lab 2.2](./LABS.md) - Image Layers
4. Complete [Lab 2.3](./LABS.md) - Multi-Stage Build
5. Review [Interview Questions](./INTERVIEW.md)
6. Update [CHECKLIST.md](../CHECKLIST.md)

**Next Chapter:** [Chapter 3: Containers & Lifecycle](../chapter-03/)
