# Chapter 9 Interview Questions

## Q1: How to cache Docker layers in CI?

**Answer:**
```yaml
- uses: docker/build-push-action@v5
  with:
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

## Q2: Image tagging strategy?

**Answer:**
```
latest       → Always most recent
v1.0.0       → Semver
git-sha      → Immutable reference
branch-name  → Development
```

## Q3: How to scan in CI?

**Answer:**
```yaml
- name: Scan
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: myapp:latest
    exit-code: 1
    severity: CRITICAL
```

## Q4: Private registry login?

**Answer:**
```bash
docker login registry.example.com -u user -p pass
docker push registry.example.com/myapp:latest
```
