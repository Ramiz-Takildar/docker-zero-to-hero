# Chapter 2 Labs: Images & Dockerfiles

## Lab 2.1: Write Your First Dockerfile

**Objective:** Create a Dockerfile for a simple web application.

**Time:** 45 minutes

### Instructions

1. Create a simple HTML file:
```bash
mkdir -p ~/docker-labs/lab2
cd ~/docker-labs/lab2
cat > index.html << 'HTMLEOF'
<!DOCTYPE html>
<html>
<head><title>Docker Lab</title></head>
<body>
<h1>Hello from Docker!</h1>
<p>This page is served from a custom Docker image.</p>
</body>
</html>
HTMLEOF
```

2. Create a Dockerfile:
```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/
EXPOSE 80
```

3. Build and run:
```bash
docker build -t mynginx:1.0 .
docker run -d -p 8080:80 --name myweb mynginx:1.0
curl http://localhost:8080
```

### Verification
- [ ] Image built successfully
- [ ] Container serves custom HTML
- [ ] Can view page in browser

---

## Lab 2.2: Image Layers with Dive

**Objective:** Analyze and understand Docker image layers.

**Time:** 30 minutes

### Instructions

1. Install dive:
```bash
brew install dive  # macOS
```

2. Analyze nginx image:
```bash
dive nginx:alpine
```

3. Explore the interactive interface:
- Tab: Switch between layers and file view
- Ctrl+F: Filter files
- Ctrl+W: Show wasted space

4. Build an image with wasted space:
```dockerfile
FROM ubuntu
RUN apt-get update
RUN apt-get install -y curl
RUN apt-get install -y vim
RUN rm -rf /var/lib/apt/lists/*
```

5. Compare with optimized version:
```dockerfile
FROM ubuntu
RUN apt-get update && apt-get install -y curl vim \
    && rm -rf /var/lib/apt/lists/*
```

### Verification
- [ ] Dive installed and working
- [ ] Can analyze image layers
- [ ] Understand the impact of layer caching

---

## Lab 2.3: Multi-Stage Build

**Objective:** Create an optimized multi-stage build.

**Time:** 60 minutes

### Instructions

1. Create a Go application:
```bash
cd ~/docker-labs/lab2
cat > main.go << 'GOEOF'
package main
import "fmt"
func main() { fmt.Println("Hello, Docker!") }
GOEOF
```

2. Create unoptimized Dockerfile:
```dockerfile
FROM golang:1.21
WORKDIR /app
COPY main.go .
RUN go build -o app main.go
CMD ["./app"]
```

3. Build and check size:
```bash
docker build -t go-app:single -f Dockerfile.single .
docker images go-app
```

4. Create optimized multi-stage Dockerfile:
```dockerfile
FROM golang:1.21 AS builder
WORKDIR /app
COPY main.go .
RUN go build -o app main.go

FROM alpine:latest
WORKDIR /root/
COPY --from=builder /app/app .
CMD ["./app"]
```

5. Build and compare:
```bash
docker build -t go-app:multi -f Dockerfile.multi .
docker images go-app
```

### Verification
- [ ] Single-stage image > 1GB
- [ ] Multi-stage image < 20MB
- [ ] Both run correctly

---

## Summary

You should now be able to:
- ✅ Write Dockerfiles from scratch
- ✅ Build and tag images
- ✅ Analyze image layers
- ✅ Create multi-stage builds
- ✅ Optimize image size
