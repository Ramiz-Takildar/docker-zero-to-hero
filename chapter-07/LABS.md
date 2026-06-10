# Chapter 7 Labs: Optimization

## Lab 7.1: Multi-Stage Node.js

```dockerfile
# Build stage
FROM node:18 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production stage
FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY package.json ./
EXPOSE 3000
CMD ["node", "dist/main.js"]
```

## Lab 7.2: Build Cache

```bash
# Build with cache
docker build -t app:v1 .

# Make small change, rebuild
docker build -t app:v2 .

# Check cache usage
docker history app:v2

# No cache build
docker build --no-cache -t app:nocache .
```

## Lab 7.3: Image Analysis

```bash
# Install dive
brew install dive

# Analyze image
dive nginx:alpine

# Compare sizes
docker images
```
