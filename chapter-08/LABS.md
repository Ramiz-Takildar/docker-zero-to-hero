# Chapter 8 Labs: Security

## Lab 8.1: Non-Root User

```dockerfile
FROM nginx:alpine
RUN adduser -D -u 1000 appuser
COPY --chown=appuser:appuser default.conf /etc/nginx/conf.d/
USER appuser
```

## Lab 8.2: Security Scanning

```bash
# Install Trivy
brew install trivy

# Scan image
trivy image nginx:latest

# Fail on HIGH/CRITICAL
trivy image --exit-code 1 --severity HIGH,CRITICAL nginx
```

## Lab 8.3: Capability Drop

```bash
# Drop all capabilities
docker run --cap-drop=all nginx

# Add only needed
docker run --cap-drop=all --cap-add=NET_BIND_SERVICE nginx

# View capabilities
docker run alpine sh -c 'cat /proc/self/status | grep Cap'
```
