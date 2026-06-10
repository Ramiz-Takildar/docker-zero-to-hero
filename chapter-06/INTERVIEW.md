# Chapter 6 Interview Questions

## Q1: Difference between docker-compose and docker compose?

**Answer:**
- `docker-compose`: Python-based, standalone (v1)
- `docker compose`: Go-based, integrated into Docker CLI (v2)

## Q2: What is depends_on?

**Answer:**
- Starts containers in order
- Does NOT wait for "ready" state
- For readiness, use health checks + wait scripts

## Q3: How to use environment variables?

**Answer:**
```yaml
environment:
  - DB_HOST=postgres
  - DB_PASSWORD=${DB_PASSWORD}
```

## Q4: Difference between up and start?

**Answer:**
- `up`: Create and start (also builds if needed)
- `start`: Start existing containers
