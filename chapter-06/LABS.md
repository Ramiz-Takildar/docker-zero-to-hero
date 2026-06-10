# Chapter 6 Labs: Docker Compose

## Lab 6.1: First Compose File

```yaml
# docker-compose.yml
version: '3.8'

services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/share/nginx/html:ro

  redis:
    image: redis:alpine
```

```bash
docker compose up -d
docker compose ps
docker compose logs -f web
docker compose down
```

## Lab 6.2: Full Stack Application

```yaml
version: '3.8'

services:
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    environment:
      - API_URL=http://backend:8000
    depends_on:
      - backend

  backend:
    build: ./backend
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://db:5432/app
    depends_on:
      - db

  db:
    image: postgres:15
    environment:
      POSTGRES_DB: app
      POSTGRES_PASSWORD: secret
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

## Lab 6.3: Profiles

```yaml
version: '3.8'

services:
  app:
    build: .

  test:
    build:
      context: .
      target: test
    profiles:
      - test
```

```bash
docker compose up -d          # Only app
docker compose --profile test up -d  # Includes test
```
