# Chapter 7 Interview Questions

## Q1: Benefits of multi-stage builds?

**Answer:**
1. Smaller final images
2. No build tools in production
3. Better security
4. Faster deployments

## Q2: How to copy between stages?

**Answer:**
```dockerfile
COPY --from=builder /app/out .
COPY --from=nginx:alpine /etc/nginx/nginx.conf .
```

## Q3: How to disable build cache?

**Answer:**
```bash
docker build --no-cache .
```

## Q4: Tools for image analysis?

**Answer:**
- dive: Layer exploration
- docker history: Layer history
- docker inspect: Detailed info
