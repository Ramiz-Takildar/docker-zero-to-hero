# Chapter 9 Labs: CI/CD

## Lab 9.1: GitHub Actions

Create `.github/workflows/docker.yml`:

```yaml
name: Docker CI
on: [push]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Build image
        run: docker build -t myapp:${{ github.sha }} .
      
      - name: Test image
        run: docker run myapp:${{ github.sha }} npm test
```

## Lab 9.2: Docker Hub Push

```bash
# Login
docker login

# Build with tags
docker build -t username/app:latest -t username/app:v1.0 .

# Push
docker push username/app --all-tags
```

## Lab 9.3: Multi-Arch Build

```bash
# Create builder
docker buildx create --use

# Build for multiple platforms
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t username/app:latest \
  --push .
```
