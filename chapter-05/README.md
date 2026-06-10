# Chapter 5: Storage & Volumes

## 📚 Learning Objectives

- Understand Docker storage options
- Use named volumes for persistence
- Use bind mounts for development
- Understand volume drivers
- Manage volume lifecycle

**Estimated Time:** 2 days  
**Labs:** 3

---

## 💾 Storage Types

| Type | Description | Use Case |
|------|-------------|----------|
| **Volume** | Docker-managed | Persistent data |
| **Bind Mount** | Host path mounted | Development |
| **tmpfs** | In-memory | Sensitive data |

### Named Volumes

```bash
# Create volume
docker volume create mydata

# Use volume
docker run -v mydata:/data nginx

# Inspect
docker volume inspect mydata
```

### Bind Mounts

```bash
# Mount host path
docker run -v $(pwd)/src:/app/src node:18

# Read-only
docker run -v $(pwd)/config:/app/config:ro nginx
```

### tmpfs Mounts

```bash
docker run --tmpfs /app/cache:rw,noexec,nosuid,size=100m nginx
```

---

## 🔗 Next Steps

1. Complete [Labs](./LABS.md)
2. Review [Interview Questions](./INTERVIEW.md)
