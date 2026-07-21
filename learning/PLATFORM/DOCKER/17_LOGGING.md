# 17 — Logging

## Theory

### How Container Logging Works
Docker captures everything written to **stdout and stderr** of PID 1. This is the log stream. Applications should log to stdout/stderr — not to files — in containers.

```
App → stdout/stderr → Docker log driver → destination
```

### Log Drivers

| Driver | Description | Use When |
|--------|-------------|---------|
| `json-file` | JSON files on host disk (default) | Development; small scale |
| `local` | Binary format, compressed, faster than json-file | Production single-host |
| `journald` | Systemd journal | Linux hosts with systemd |
| `syslog` | Syslog protocol | Centralized syslog servers |
| `fluentd` | Fluentd forwarder | EFK/ELK stacks |
| `awslogs` | CloudWatch Logs | AWS deployments |
| `gcplogs` | Google Cloud Logging | GCP deployments |
| `splunk` | Splunk HEC | Splunk environments |
| `none` | Discard all logs | Batch jobs, silence |
| `gelf` | Graylog Extended Log Format | Graylog |

### Configuring Log Drivers

```bash
# Per-container
docker run --log-driver json-file \
  --log-opt max-size=10m \
  --log-opt max-file=3 \
  myapp

# Global default in /etc/docker/daemon.json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3",
    "compress": "true",
    "labels": "app,environment",
    "env": "NODE_ENV,HOSTNAME"
  }
}
```

### json-file Driver Options

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",      // rotate when file exceeds 10MB
    "max-file": "3",        // keep 3 rotated files (30MB total max)
    "compress": "true",     // gzip rotated files
    "tag": "{{.ImageName}}/{{.Name}}/{{.ID}}"  // log tag
  }
}
```

Without `max-size`, json-file logs grow unboundedly. In production, this fills your disk. Always set max-size.

### Log File Location

```bash
# Find log files for a container
docker inspect CONTAINER --format '{{.LogPath}}'
# /var/lib/docker/containers/<id>/<id>-json.log

# Read raw log file
sudo cat $(docker inspect CONTAINER --format '{{.LogPath}}')
# Each line: {"log":"text\n","stream":"stdout","time":"2024-01-01T..."}
```

### `docker logs` Command

```bash
docker logs CONTAINER                    # all logs
docker logs -f CONTAINER                 # follow (tail -f)
docker logs --tail 100 CONTAINER         # last 100 lines
docker logs --since 30m CONTAINER        # last 30 minutes
docker logs --since "2024-01-01" CONTAINER
docker logs --until "2024-01-02" CONTAINER
docker logs -t CONTAINER                 # include timestamps
docker logs --details CONTAINER          # include extra attributes

# Combine
docker logs -f --tail 50 -t CONTAINER
```

Note: `docker logs` only works with `json-file`, `local`, and `journald` drivers. With `fluentd` or `awslogs`, logs go to the external system — `docker logs` shows nothing.

### Structured Logging

Applications should emit structured JSON logs for better searchability:

```python
# Python structured logging
import logging
import json
import sys

class JSONFormatter(logging.Formatter):
    def format(self, record):
        log = {
            "timestamp": self.formatTime(record),
            "level": record.levelname,
            "message": record.getMessage(),
            "logger": record.name,
        }
        if record.exc_info:
            log["exception"] = self.formatException(record.exc_info)
        return json.dumps(log)

handler = logging.StreamHandler(sys.stdout)
handler.setFormatter(JSONFormatter())
logging.getLogger().addHandler(handler)
logging.getLogger().setLevel(logging.INFO)

# Usage
logging.info("Request processed", extra={"user_id": 123, "duration_ms": 45})
```

```javascript
// Node.js with pino (structured logging)
const pino = require('pino');
const logger = pino({ level: 'info' });
logger.info({ userId: 123, durationMs: 45 }, 'Request processed');
```

### Fluentd/Fluent Bit Integration

Fluent Bit is the lightweight log forwarder for container environments:

```yaml
# compose.yaml
services:
  app:
    image: myapp
    logging:
      driver: fluentd
      options:
        fluentd-address: fluent-bit:24224
        tag: myapp.{{.Name}}
    depends_on:
      - fluent-bit

  fluent-bit:
    image: fluent/fluent-bit:3
    volumes:
      - ./fluent-bit.conf:/fluent-bit/etc/fluent-bit.conf
    ports:
      - "24224:24224"
```

### Log Labels and Environment Tags

```bash
# Tag logs with metadata
docker run \
  --log-driver json-file \
  --log-opt labels=app,environment \
  --log-opt env=NODE_ENV \
  --label app=myservice \
  --label environment=prod \
  -e NODE_ENV=production \
  myapp

# Now each log entry has: {"log":"...","attrs":{"app":"myservice","environment":"prod","NODE_ENV":"production"}}
```

### Compose Logging Configuration

```yaml
services:
  api:
    image: myapp
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "5"
        compress: "true"
        tag: "{{.ImageName}}/{{.Name}}"
```

---

## Key Commands Reference

| Command | Purpose |
|---------|---------|
| `docker logs -f --tail 50` | Follow last 50 lines |
| `docker logs --since 1h` | Logs from last hour |
| `docker inspect ... LogPath` | Find log file on host |
| `docker run --log-driver` | Set driver per container |
| `docker run --log-opt max-size=10m` | Rotation size |

---

## Lab Exercises

**Exercise 1**: json-file rotation.
```bash
docker run -d --name log-test \
  --log-driver json-file \
  --log-opt max-size=1m \
  --log-opt max-file=3 \
  alpine sh -c "while true; do date; sleep 0.01; done"

# Watch log file grow and rotate
LOG_PATH=$(docker inspect log-test --format '{{.LogPath}}')
watch "ls -lh ${LOG_PATH%/*}/"
# After a bit: see multiple rotated files appear
docker rm -f log-test
```

**Exercise 2**: none driver for silence.
```bash
docker run --rm --log-driver none alpine echo "this is silent"
docker logs ...   # won't work — can't get logs from none driver
```

**Exercise 3**: Filter logs by time.
```bash
docker run -d --name time-test alpine sh -c "while true; do echo hello; sleep 5; done"
sleep 30
docker logs --since 15s time-test   # only last 15 seconds of logs
docker logs --since 30s --until 15s time-test   # 15s window
docker rm -f time-test
```

**Exercise 4**: Structured log output.
```bash
docker run --rm python:3.12-slim python3 -c "
import json, sys, datetime

def log(level, msg, **kwargs):
    entry = {'ts': datetime.datetime.utcnow().isoformat(), 'level': level, 'msg': msg, **kwargs}
    print(json.dumps(entry), flush=True)

log('INFO', 'Service started', version='1.0', port=8080)
log('INFO', 'Request handled', method='GET', path='/', duration_ms=12)
log('ERROR', 'Database connection failed', host='db', port=5432)
"
```

---

## Gotchas / Traps
- **Default `json-file` has no rotation**. Without `max-size`, logs grow forever. A long-running container can fill your entire disk. Always set this in `daemon.json` as a global default.
- **`docker logs` doesn't work with remote drivers** (fluentd, awslogs). Once you switch to a centralized log driver, you lose `docker logs`. Have a plan for debugging without it (check the log aggregator instead).
- **stdout buffering**: Python and other languages buffer stdout by default. In containers, use `python -u` flag or `PYTHONUNBUFFERED=1` env var, or logs will be delayed/lost on crash.
- **Log driver failures**: if your log driver (e.g., fluentd) is unavailable, containers using `blocking` mode will hang. Use `mode: non-blocking` with a buffer for resilience.
- Logs are stored as JSON strings, not parsed objects. If your app writes JSON to stdout, docker stores it as an escaped string. Fluent Bit/Fluentd can parse and extract the inner JSON.

## Next

→ [[18_HEALTH_CHECKS]] — HEALTHCHECK instruction, restart policies, dependency ordering
