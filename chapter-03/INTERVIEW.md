# Chapter 3 Interview Questions

## Q1: What are Docker restart policies?

**Answer:**
| Policy | Behavior |
|--------|----------|
| no | Never restart |
| on-failure | Restart on non-zero exit |
| always | Always restart |
| unless-stopped | Always restart unless manually stopped |

## Q2: What's the difference between docker stop and docker kill?

**Answer:**
- `stop`: Sends SIGTERM, waits 10s, then SIGKILL
- `kill`: Sends SIGKILL immediately

## Q3: How do you implement health checks?

**Answer:**
```dockerfile
HEALTHCHECK --interval=30s --timeout=3s \
    CMD curl -f http://localhost/health || exit 1
```

## Q4: What's the difference between exec and attach?

**Answer:**
- `exec`: Run new process in container
- `attach`: Connect to existing main process

## Q5: Exit code 137 means what?

**Answer:**
137 = 128 + 9 = SIGKILL
Usually caused by OOM killer or `docker kill`
