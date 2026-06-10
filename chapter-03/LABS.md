# Chapter 3 Labs: Containers & Lifecycle

## Lab 3.1: Container Lifecycle

Practice container lifecycle operations:

```bash
# Create container
docker create --name lifecycle-test nginx

# Start it
docker start lifecycle-test
docker ps

# Stop gracefully
docker stop lifecycle-test
docker ps -a

# Restart
docker start lifecycle-test

# Pause/unpause
docker pause lifecycle-test
docker ps  # Shows (Paused)
docker unpause lifecycle-test

# Kill immediately
docker kill lifecycle-test

# Remove
docker rm lifecycle-test
```

## Lab 3.2: Resource Management

Test resource limits:

```bash
# Memory limit
docker run -d --name mem-test -m 64m alpine sleep 3600
docker stats mem-test

# CPU limit
docker run -d --name cpu-test --cpus=0.5 alpine sleep 3600
docker stats cpu-test

# Stress test (in another terminal)
docker exec mem-test sh -c 'tail /dev/zero'
# Container exits with OOM

docker rm -f mem-test cpu-test
```

## Lab 3.3: Health Checks

Create a container with health check:

```dockerfile
FROM nginx:alpine
HEALTHCHECK --interval=10s --timeout=3s \
    CMD wget --quiet --tries=1 --spider http://localhost/ || exit 1
```

```bash
docker build -t health-test .
docker run -d --name health-nginx health-test

# Check health
docker ps
docker inspect --format='{{.State.Health.Status}}' health-nginx
docker inspect --format='{{json .State.Health}}' health-nginx | jq

# Stop nginx inside container
docker exec health-nginx pkill nginx

# Watch health status change
docker ps
docker inspect --format='{{.State.Health.Status}}' health-nginx
```

---

## Verification

- [ ] Can create, start, stop, remove containers
- [ ] Can set memory and CPU limits
- [ ] Can implement health checks
- [ ] Understand container states
