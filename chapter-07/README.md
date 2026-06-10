# Chapter 7: Multi-Stage Builds & Optimization

## 📚 Learning Objectives

- Create multi-stage Dockerfiles
- Optimize image size
- Leverage build cache effectively
- Use BuildKit features
- Analyze image efficiency

**Estimated Time:** 3 days  
**Labs:** 3

---

## 🎯 Multi-Stage Builds

```dockerfile
# Build stage
FROM golang:1.21 AS builder
WORKDIR /app
COPY . .
RUN go build -o myapp

# Production stage
FROM alpine:latest
COPY --from=builder /app/myapp /usr/local/bin/
CMD ["myapp"]
```

### Benefits

| Aspect | Before | After |
|--------|--------|-------|
| Size | 1 GB | 20 MB |
| Attack surface | Large | Minimal |
| Build tools | Included | Excluded |

---

## 🔗 Next Steps

1. Complete [Labs](./LABS.md)
2. Review [Interview Questions](./INTERVIEW.md)
