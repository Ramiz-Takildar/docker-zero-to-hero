# Chapter 5 Labs: Storage

## Lab 5.1: Named Volumes

```bash
# Create volume
docker volume create pgdata

# Run with volume
docker run -d \
  --name postgres \
  -v pgdata:/var/lib/postgresql/data \
  -e POSTGRES_PASSWORD=secret \
  postgres:15

# Create data
docker exec -it postgres psql -U postgres -c "CREATE TABLE test (id int);"

# Remove and recreate
docker rm -f postgres
docker run -d \
  --name postgres2 \
  -v pgdata:/var/lib/postgresql/data \
  -e POSTGRES_PASSWORD=secret \
  postgres:15

# Verify data persisted
docker exec -it postgres2 psql -U postgres -c "SELECT * FROM test;"
```

## Lab 5.2: Bind Mounts

```bash
# Create local directory
mkdir -p ~/docker-dev/myapp
echo "console.log('Hello');" > ~/docker-dev/myapp/index.js

# Mount for development
docker run -it --rm \
  -v ~/docker-dev/myapp:/app \
  -w /app \
  node:18-alpine node index.js

# Edit index.js on host, rerun container
```

## Lab 5.3: Volume Drivers

```bash
# Local driver (default)
docker volume create --driver local myvol

# List plugins
docker plugin ls

# Third-party drivers available:
# - NFS
# - EBS
# - Azure File
```
