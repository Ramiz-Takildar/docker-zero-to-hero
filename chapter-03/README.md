# Chapter 3: Containers & Lifecycle

## 📚 Learning Objectives

- Manage container lifecycle (create, start, stop, remove)
- Understand container states and transitions
- Implement health checks
- Manage container resources (CPU, memory)
- Configure container restart policies

**Estimated Time:** 2 days  
**Labs:** 3

---

## 🔄 Container Lifecycle

```
Created → Running → Paused → Stopped → Deleted
              ↓
           Exited
```

| State | Description |
|-------|-------------|
| **Created** | Container exists but not started |
| **Running** | Actively executing |
| **Paused** | Frozen but still exists |
| **Stopped** | Exited, can be restarted |
| **Deleted** | Removed from system |

### Lifecycle Commands

```bash
# Create only (don't start)
docker create --name myapp nginx

# Start a created container
docker start myapp

# Stop gracefully
docker stop myapp

# Kill immediately
docker kill myapp

# Restart
docker restart myapp

# Pause/unpause
docker pause myapp
docker unpause myapp

# Remove
docker rm myapp
```

---

## ⚙️ Container Configuration

### Resource Limits

```bash
# Memory limits
docker run -m 512m --memory-swap 1g nginx

# CPU limits
docker run --cpus=1.5 nginx         # 1.5 cores
docker run --cpu-shares 512 nginx   # Relative weight

# Combined
docker run \
  --memory=512m \
  --cpus=1.0 \
  --pids-limit=100 \
  nginx
```

### Restart Policies

| Policy | Behavior |
|--------|----------|
| `no` | Never restart (default) |
| `on-failure` | Restart on error |
| `always` | Always restart |
| `unless-stopped` | Always restart unless manually stopped |

```bash
docker run --restart unless-stopped nginx
docker run --restart on-failure:5 nginx  # Max 5 retries
```

---

## 🏥 Health Checks

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -f http://localhost/ || exit 1
```

```bash
# Check health status
docker inspect --format='{{.State.Health.Status}}' myapp
docker ps  # Shows health in status column
```

---

## 📝 Container Operations

### Exec into Running Container

```bash
# Interactive shell
docker exec -it myapp /bin/bash
docker exec -it myapp /bin/sh

# Single command
docker exec myapp ps aux
docker exec myapp cat /etc/os-release
```

### Logs

```bash
# View logs
docker logs myapp

# Follow mode
docker logs -f myapp

# Last 100 lines
docker logs --tail 100 myapp

# Since timestamp
docker logs --since 10m myapp
```

### Stats and Monitoring

```bash
# Live stats
docker stats

# Single container
docker stats myapp

# No stream (one shot)
docker stats --no-stream
```

---

## 🔗 Next Steps

1. Complete [Labs](./LABS.md)
2. Review [Interview Questions](./INTERVIEW.md)
3. Update [CHECKLIST.md](../CHECKLIST.md)
4. Move to [Chapter 4](../chapter-04/)
