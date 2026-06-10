# Chapter 10: Production Best Practices

## 📚 Learning Objectives

- Monitor container metrics
- Implement centralized logging
- Troubleshoot container issues
- Understand Docker in production
- Prepare for orchestration (K8s)

**Estimated Time:** 4 days  
**Labs:** 3

---

## 📊 Monitoring

### Docker Stats

```bash
# Live metrics
docker stats

# Single container
docker stats mycontainer

# No stream
docker stats --no-stream --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}"
```

### Prometheus Metrics

```bash
# Enable metrics in daemon.json
{
  "metrics-addr": "0.0.0.0:9323",
  "experimental": true
}
```

---

## 📝 Logging

### Log Drivers

| Driver | Description |
|--------|-------------|
| json-file | Default, local |
| syslog | System logging |
| journald | systemd journal |
| fluentd | External collector |
| awslogs | CloudWatch |

```bash
# Configure log driver
docker run --log-driver fluentd --log-opt fluentd-address=localhost:24224 nginx
```

### View Logs

```bash
# Follow logs
docker logs -f myapp

# Last 100 lines
docker logs --tail 100 myapp

# Since timestamp
docker logs --since 10m myapp

# Timestamps
docker logs -t myapp
```

---

## 🔧 Troubleshooting

### Debug Commands

```bash
# Container info
docker inspect mycontainer

# Process list
docker top mycontainer

# Resource usage
docker stats mycontainer

# Events
docker events

# System info
docker system df -v
```

### Common Issues

| Issue | Solution |
|-------|----------|
| OOM | Increase memory limit |
| Exit 137 | OOM or force kill |
| Bind error | Check port conflicts |
| Permission denied | Check user permissions |

---

## 🚀 Production Checklist

- [ ] Run as non-root
- [ ] Resource limits set
- [ ] Health checks configured
- [ ] Logging configured
- [ ] Secrets externalized
- [ ] Read-only filesystem
- [ ] Minimal base image
- [ ] Multi-stage builds
- [ ] Scanned for vulnerabilities
- [ ] Monitoring enabled

---

## 🔗 Next Steps

1. Complete [Labs](./LABS.md)
2. Review [Interview Questions](./INTERVIEW.md)
3. Update [CHECKLIST.md](../CHECKLIST.md)
4. Move to Kubernetes course!
