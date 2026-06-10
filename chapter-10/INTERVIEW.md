# Chapter 10 Interview Questions

## Q1: How to monitor Docker containers?

**Answer:**
```bash
docker stats              # Built-in
cAdvisor                  # Container metrics
Prometheus + Grafana      # Full solution
Datadog/New Relic         # Commercial
```

## Q2: Common exit codes?

**Answer:**
| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | General error |
| 125 | Docker daemon error |
| 126 | Cannot invoke |
| 127 | Command not found |
| 137 | SIGKILL (OOM/force kill) |
| 143 | SIGTERM |

## Q3: Production logging best practices?

**Answer:**
1. Centralized log aggregation
2. Structured logging (JSON)
3. Correlation IDs
4. Rotate logs
5. Configure log drivers

## Q4: What's next after Docker?

**Answer:**
- Docker Swarm (simple orchestration)
- Kubernetes (production orchestration)
- Nomad (HashiCorp)
- AWS ECS/Fargate (managed)
