# Chapter 4 Labs: Networking

## Lab 4.1: Bridge Networks

```bash
# Create network
docker network create web-tier

# Run database
docker run -d \
  --name postgres \
  --network web-tier \
  -e POSTGRES_PASSWORD=secret \
  postgres:15

# Run web app
docker run -d \
  --name webapp \
  --network web-tier \
  -p 3000:3000 \
  node:18-alpine

# Test connectivity
docker exec webapp ping -c 3 postgres
```

## Lab 4.2: Custom DNS

```bash
# Create network with custom DNS
docker network create --subnet 172.20.0.0/16 mynet

# Run containers with aliases
docker run -d --name db --network mynet \
  --network-alias database mysql

docker run -d --name api --network mynet \
  --network-alias backend node:18

# Test DNS
docker exec api nslookup database
```

## Lab 4.3: Expose vs Publish

```dockerfile
FROM nginx
EXPOSE 80  # Documentation only
```

```bash
# Difference:
docker run nginx         # Port 80 not accessible from host
docker run -p 8080:80 nginx  # Published to host port 8080
```
