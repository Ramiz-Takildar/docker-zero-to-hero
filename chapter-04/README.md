# Chapter 4: Networking

## 📚 Learning Objectives

- Understand Docker network drivers
- Create custom networks
- Enable container-to-container communication
- Configure DNS within networks
- Expose and publish ports

**Estimated Time:** 3 days  
**Labs:** 3

---

## 🌐 Network Drivers

| Driver | Description | Use Case |
|--------|-------------|----------|
| **bridge** | Default, isolated | Single host |
| **host** | Uses host networking | Performance |
| **overlay** | Multi-host networking | Swarm/K8s |
| **macvlan** | MAC address per container | Legacy apps |
| **none** | No networking | Isolated |

### Default Bridge Network

```bash
# List networks
docker network ls

# Inspect default bridge
docker network inspect bridge

# Run on default bridge
docker run -d --name web nginx
```

### Custom Bridge Network

```bash
# Create network
docker network create mynet

# Run containers on network
docker run -d --name web --network mynet nginx
docker run -d --name app --network mynet alpine sleep 3600

# DNS resolution works automatically
docker exec app ping -c 3 web
```

### Port Publishing

```bash
# Publish port
docker run -d -p 8080:80 nginx          # Host:Container
docker run -d -p 80 nginx               # Random host port
docker run -d -p 127.0.0.1:8080:80 nginx # Bind to localhost only
docker run -d -p 8080-8090:80-90 nginx   # Range
```

---

## 🔗 Next Steps

1. Complete [Labs](./LABS.md)
2. Review [Interview Questions](./INTERVIEW.md)
