# Chapter 5 Interview Questions

## Q1: Volume vs Bind Mount?

**Answer:**
| Volume | Bind Mount |
|--------|-----------|
| Docker-managed | Host path |
| Better portability | Host-specific |
| Recommended for data | Dev/sync |

## Q2: Where are Docker volumes stored?

**Answer:**
```
Linux: /var/lib/docker/volumes/
macOS: ~/Library/Containers/com.docker.docker/Data/
Windows: \\wsl$\docker-desktop-data\version-pack-data\
```

## Q3: How to backup a volume?

**Answer:**
```bash
# Backup
docker run --rm -v mydata:/data -v $(pwd):/backup alpine \
    tar cvf /backup/backup.tar /data

# Restore
docker run --rm -v mydata:/data -v $(pwd):/backup alpine \
    tar xvf /backup/backup.tar -C /
```

## Q4: What happens to data when container is removed?

**Answer:**
- Volume: Data persists
- Bind mount: Data persists on host
- Container layer: Data lost
