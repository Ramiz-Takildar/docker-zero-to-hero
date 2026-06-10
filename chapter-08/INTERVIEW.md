# Chapter 8 Interview Questions

## Q1: Why run as non-root?

**Answer:**
- Container compromise → limited damage
- Follow least privilege principle
- Prevent privilege escalation

## Q2: Linux capabilities in Docker?

**Answer:**
Fine-grained privileges instead of full root:
```bash
--cap-add NET_ADMIN
--cap-drop ALL
```

## Q3: How to scan images?

**Answer:**
```bash
# Docker Hub
docker scan myimage

# Trivy
trivy image myimage

# Clair
clair-scanner myimage
```

## Q4: Secrets handling?

**Answer:**
1. Environment variables (basic)
2. Docker secrets (Swarm)
3. External secret managers (Vault, etc.)
4. Never commit secrets to images
