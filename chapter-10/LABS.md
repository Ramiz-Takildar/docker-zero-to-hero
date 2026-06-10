# Chapter 10 Labs: Production

## Lab 10.1: Monitoring with cAdvisor

```bash
# Run cAdvisor
docker run \
  --volume=/:/rootfs:ro \
  --volume=/var/run:/var/run:ro \
  --volume=/sys:/sys:ro \
  --volume=/var/lib/docker/:/var/lib/docker:ro \
  --publish=8080:8080 \
  --detach=true \
  --name=cadvisor \
  gcr.io/cadvisor/cadvisor:latest

# Access http://localhost:8080
```

## Lab 10.2: Centralized Logging

```bash
# Run ELK stack (simplified)
docker run -d --name elasticsearch -p 9200:9200 \
  -e "discovery.type=single-node" \
  elasticsearch:8.11.0

docker run -d --name logstash -p 5000:5000 logstash:8.11.0

docker run -d --name kibana -p 5601:5601 kibana:8.11.0

# Send logs to logstash
docker run --log-driver syslog \
  --log-opt syslog-address=tcp://localhost:5000 nginx
```

## Lab 10.3: Troubleshooting

```bash
# Create problematic container
docker run -d --name problem -m 50m alpine \
  sh -c 'yes | head -c 100M > /dev/null && sleep 3600'

# Monitor
docker stats problem

# Check events
docker events --filter container=problem

# Inspect after exit
docker inspect problem --format='{{.State}}'

# View exit code
docker inspect problem --format='{{.State.ExitCode}}'
# 137 = SIGKILL = OOM
```
