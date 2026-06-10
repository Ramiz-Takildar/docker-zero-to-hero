# Chapter 9: CI/CD Integration

## 📚 Learning Objectives

- Build images in CI/CD pipelines
- Push to Docker registries
- Implement automated testing
- Use multi-arch builds
- Tag and version images

**Estimated Time:** 3 days  
**Labs:** 3

---

## 🔄 CI/CD Pipeline

### GitHub Actions

```yaml
name: Build and Push
on: [push]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
      
      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}
      
      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          push: true
          tags: user/app:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

### Registry Operations

```bash
# Tag for registry
docker tag myapp:latest registry.example.com/myapp:1.0

# Push
docker push registry.example.com/myapp:1.0

# Pull
docker pull registry.example.com/myapp:1.0
```

---

## 🔗 Next Steps

1. Complete [Labs](./LABS.md)
2. Review [Interview Questions](./INTERVIEW.md)
