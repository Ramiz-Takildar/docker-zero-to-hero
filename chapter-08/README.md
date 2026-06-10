# Chapter 8: Docker Security

## 📚 Learning Objectives

- Run containers as non-root
- Understand Linux capabilities
- Scan images for vulnerabilities
- Implement security best practices
- Use secrets management

**Estimated Time:** 3 days  
**Labs:** 3

---

## 🔐 Security Best Practices

### Non-Root User

```dockerfile
FROM node:18-alpine
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser
```

### Capabilities

```bash
# Drop all, add specific
docker run --cap-drop all --cap-add NET_BIND_SERVICE nginx

# Read-only filesystem
docker run --read-only --tmpfs /tmp nginx
```

### Security Scanning

```bash
# Docker scan (Docker Hub)
docker scan myimage

# Trivy
brew install trivy
trivy image myimage
```

---

## 🔗 Next Steps

1. Complete [Labs](./LABS.md)
2. Review [Interview Questions](./INTERVIEW.md)
