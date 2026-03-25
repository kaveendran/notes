# 08 — Docker Swarm: Monitoring & Logging

## Built-in Health Monitoring

```bash
# Check service status
docker service ps myapp --no-trunc

# Watch service events in real time
docker events --filter scope=swarm

# Node health
docker node ls
docker node inspect worker-1 --pretty
```

---

## Logging Drivers

Configure logging per service or globally:

```bash
# json-file (default)
docker service create --log-driver json-file \
  --log-opt max-size=10m \
  --log-opt max-file=3 \
  myapp

# syslog
docker service create --log-driver syslog \
  --log-opt syslog-address=tcp://192.168.1.100:514 \
  myapp

# Fluentd
docker service create --log-driver fluentd \
  --log-opt fluentd-address=localhost:24224 \
  --log-opt tag=myapp.{{.Name}} \
  myapp

# AWS CloudWatch
docker service create --log-driver awslogs \
  --log-opt awslogs-region=us-east-1 \
  --log-opt awslogs-group=myapp \
  myapp
```

---

## Monitoring Stack: Prometheus + Grafana

Deploy a complete monitoring stack:

```yaml
# monitoring-stack.yml
version: "3.8"

services:
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=15d'
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.role == manager
    networks:
      - monitoring

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin
    volumes:
      - grafana_data:/var/lib/grafana
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.role == manager
    networks:
      - monitoring

  node-exporter:
    image: prom/node-exporter:latest
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.sysfs=/host/sys'
    deploy:
      mode: global    # One per node
    networks:
      - monitoring

  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
    deploy:
      mode: global    # One per node
    networks:
      - monitoring

networks:
  monitoring:
    driver: overlay

volumes:
  prometheus_data:
  grafana_data:
```

### Prometheus config
```yaml
# prometheus.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'node-exporter'
    dns_sd_configs:
      - names:
          - 'tasks.node-exporter'
        type: 'A'
        port: 9100

  - job_name: 'cadvisor'
    dns_sd_configs:
      - names:
          - 'tasks.cadvisor'
        type: 'A'
        port: 8080
```

---

## Visualizer

See service placement across nodes visually:

```bash
docker service create \
  --name visualizer \
  --publish 8080:8080 \
  --constraint 'node.role==manager' \
  --mount type=bind,source=/var/run/docker.sock,target=/var/run/docker.sock \
  dockersamples/visualizer
```

Open: `http://manager-ip:8080`

---

## ELK Stack for Logging

```yaml
# logging-stack.yml
version: "3.8"

services:
  elasticsearch:
    image: elasticsearch:8.11.0
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
    volumes:
      - es_data:/usr/share/elasticsearch/data
    deploy:
      replicas: 1
    networks:
      - logging

  logstash:
    image: logstash:8.11.0
    volumes:
      - ./logstash.conf:/usr/share/logstash/pipeline/logstash.conf
    deploy:
      replicas: 1
    networks:
      - logging

  kibana:
    image: kibana:8.11.0
    ports:
      - "5601:5601"
    environment:
      ELASTICSEARCH_HOSTS: http://elasticsearch:9200
    deploy:
      replicas: 1
    networks:
      - logging

networks:
  logging:
    driver: overlay

volumes:
  es_data:
```

---

## Key Metrics to Watch

| Metric | Tool | Why |
|--------|------|-----|
| Container CPU/Memory | cAdvisor | Resource usage |
| Node CPU/Memory/Disk | node-exporter | Host health |
| Service task restarts | Prometheus | Crash loops |
| Request latency/errors | App metrics | Business health |
| Swarm events | docker events | Scheduling activity |

---

## Alerting with Prometheus AlertManager

```yaml
# Add to monitoring-stack.yml
  alertmanager:
    image: prom/alertmanager:latest
    ports:
      - "9093:9093"
    volumes:
      - ./alertmanager.yml:/etc/alertmanager/alertmanager.yml
    deploy:
      replicas: 1
    networks:
      - monitoring
```

---

## Next Steps
Swarm theory complete! Move to practicals:
→ `PRACTICALS/P01_first_swarm.md`
