# Chapter 6: Docker Compose

## 📚 Learning Objectives

- Write docker-compose.yml files
- Manage multi-container applications
- Use environment variables
- Implement service dependencies
- Use profiles and scaling

**Estimated Time:** 3 days  
**Labs:** 3

---

## 📋 Docker Compose Basics

### Simple Compose File

```yaml
version: '3.8'

services:
  web:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./html:/usr/share/nginx/html

  db:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: secret
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

### Key Commands

```bash
# Start services
docker compose up -d

# View logs
docker compose logs -f

# Stop services
docker compose down

# Scale a service
docker compose up -d --scale web=3

# Build images
docker compose build
```

---

## 🔗 Next Steps

1. Complete [Labs](./LABS.md)
2. Review [Interview Questions](./INTERVIEW.md)
