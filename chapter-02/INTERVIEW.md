# Chapter 2 Interview Questions: Images & Dockerfiles

## Q1: What is the difference between COPY and ADD?

**Answer:**
| COPY | ADD |
|------|-----|
| Copy local files | Copy local files + URLs |
| No auto-extract | Auto-extracts archives |
| Preferred | Use only when needed |

**Best Practice:** Use COPY unless you need ADD's URL or extraction features.

---

## Q2: What's the difference between CMD and ENTRYPOINT?

**Answer:**
- **CMD**: Default command, overrideable at runtime
- **ENTRYPOINT**: Fixed command, prepends to arguments

```dockerfile
CMD ["echo", "hello"]     # docker run image → echo hello
                          # docker run image world → echo world

ENTRYPOINT ["echo"]       # docker run image → echo
CMD ["hello"]             # docker run image → echo hello
                          # docker run image world → echo world
```

---

## Q3: Why use multi-stage builds?

**Answer:**
1. **Smaller images**: Only copy necessary artifacts
2. **Security**: No build tools in production
3. **Efficiency**: Better resource utilization

---

## Q4: How does Docker layer caching work?

**Answer:**
- Each instruction creates a cached layer
- If layer unchanged, uses cache
- First changed layer invalidates subsequent caches
- **Optimization:** Put frequently changing layers last

---

## Q5: What is the purpose of .dockerignore?

**Answer:**
Excludes files from build context, similar to .gitignore:
- Reduces build context size
- Prevents sensitive data exposure
- Improves build performance

---

## Scenario: Building a Node.js application

Q: How would you optimize this Dockerfile?

```dockerfile
FROM node
COPY . /app
WORKDIR /app
RUN npm install
EXPOSE 3000
CMD node server.js
```

A: Optimized version:
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
USER node
EXPOSE 3000
CMD ["node", "server.js"]
```

Improvements:
1. Specific base image tag
2. Package.json copied first (better caching)
3. Production-only dependencies
4. Non-root user
5. JSON array syntax
