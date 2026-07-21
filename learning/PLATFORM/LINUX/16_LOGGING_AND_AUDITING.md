# 16 — Logging and Auditing

## Theory

### Linux Logging Architecture
```
Application
    ↓ writes to syslog socket / journald API
syslog daemon (rsyslog / syslog-ng)
    ↓ routes based on facility.severity
/var/log/syslog, /var/log/auth.log, etc.

systemd-journald (binary journal)
    ↓ optionally forwards to rsyslog
journalctl (query interface)
```

### Syslog Priority Levels
| Level | Number | Meaning |
|-------|--------|---------|
| emerg | 0 | System is unusable |
| alert | 1 | Immediate action required |
| crit | 2 | Critical conditions |
| err | 3 | Error conditions |
| warning | 4 | Warning conditions |
| notice | 5 | Normal but significant |
| info | 6 | Informational |
| debug | 7 | Debug-level messages |

### Syslog Facilities
| Facility | Source |
|----------|--------|
| kern | Kernel messages |
| user | User-level programs |
| mail | Mail subsystem |
| daemon | System daemons |
| auth | Authentication |
| syslog | syslogd messages |
| local0-7 | Custom use |

---

## Key Log Files

```bash
/var/log/syslog          # General system messages (Debian)
/var/log/messages        # General system messages (RHEL)
/var/log/auth.log        # Authentication: SSH, sudo, su (Debian)
/var/log/secure          # Authentication (RHEL)
/var/log/kern.log        # Kernel messages
/var/log/dmesg           # Boot kernel messages
/var/log/boot.log        # System boot messages
/var/log/cron            # Cron job execution
/var/log/mail.log        # Mail server
/var/log/nginx/          # Nginx access + error logs
/var/log/apache2/        # Apache logs
/var/log/mysql/          # MySQL logs
/var/log/apt/            # APT package manager
/var/log/audit/audit.log # auditd events
```

---

## rsyslog Configuration

```bash
cat /etc/rsyslog.conf
ls /etc/rsyslog.d/

# /etc/rsyslog.conf format:
# FACILITY.SEVERITY   DESTINATION
auth,authpriv.*       /var/log/auth.log
kern.*                /var/log/kern.log
*.info;auth,authpriv.none  /var/log/syslog
mail.err              /var/log/mail.err

# Wildcards:
# *.* = all facilities, all severities
# kern.=err = only kernel errors (exact match)
# kern.!err = all kernel except errors
# kern.err = kernel errors AND higher (crit, alert, emerg)

# Send to remote syslog server
*.* @192.168.1.10:514      # UDP
*.* @@192.168.1.10:514     # TCP (reliable)
*.* @@192.168.1.10:514 (o  # TCP with queue on failure

sudo systemctl restart rsyslog
```

### Sending Logs to Remote (Central Logging)
```bash
# On log server: /etc/rsyslog.conf
module(load="imudp")
input(type="imudp" port="514")
module(load="imtcp")
input(type="imtcp" port="514")

# Create per-host log files:
$template RemoteLogs,"/var/log/remote/%HOSTNAME%/%PROGRAMNAME%.log"
*.* ?RemoteLogs
```

---

## journalctl — Systemd Journal

See [[12_SYSTEMD_AND_SERVICES]] for full coverage.

```bash
# Key patterns for log analysis:
journalctl -p err                           # errors only
journalctl -u nginx --since today           # service logs today
journalctl -k --since "1 hour ago"          # kernel since 1h ago
journalctl _COMM=sudo                        # all sudo commands
journalctl _UID=1001                         # specific user's logs
journalctl -o json-pretty | jq .MESSAGE    # JSON extraction
```

---

## logrotate — Log Rotation

```bash
cat /etc/logrotate.conf          # global config
ls /etc/logrotate.d/             # per-application configs

# Example: /etc/logrotate.d/nginx
/var/log/nginx/*.log {
    daily                        # rotate daily
    missingok                    # ok if file missing
    rotate 14                    # keep 14 old logs
    compress                     # gzip old logs
    delaycompress                # compress previous run's log
    notifempty                   # don't rotate empty files
    create 0640 www-data adm    # permissions for new log
    sharedscripts                # run scripts once, not per file
    prerotate
        if [ -d /etc/logrotate.d/httpd-prerotate ]; then
            run-parts /etc/logrotate.d/httpd-prerotate
        fi
    endscript
    postrotate
        nginx -s reopen          # tell nginx to reopen logs
    endscript
}

# Test rotation (dry run)
sudo logrotate -d /etc/logrotate.d/nginx

# Force rotation now
sudo logrotate -f /etc/logrotate.conf

# Check rotation status
sudo logrotate -v /etc/logrotate.conf
cat /var/lib/logrotate/status    # last rotation times
```

---

## Log Analysis Commands

```bash
# Real-time monitoring
tail -f /var/log/syslog
tail -F /var/log/nginx/access.log          # follows through rotations
multitail /var/log/syslog /var/log/auth.log  # multiple files

# Grep patterns in logs
grep "Failed password" /var/log/auth.log
grep "Failed password" /var/log/auth.log | wc -l
grep "Accepted publickey" /var/log/auth.log | awk '{print $9}' | sort | uniq -c

# Time-based filtering
awk '/Jan  1 10:00/,/Jan  1 11:00/' /var/log/syslog

# Count occurrences
cat /var/log/nginx/access.log | awk '{print $1}' | sort | uniq -c | sort -rn | head -20
# Top 20 IP addresses by request count

# HTTP status codes
awk '{print $9}' /var/log/nginx/access.log | sort | uniq -c | sort -rn
# 200: OK, 404: Not Found, 500: Server Error, etc.

# Detect brute force
grep "Failed password" /var/log/auth.log | awk '{print $11}' | sort | uniq -c | sort -rn | head -10
# Top IPs trying to brute force SSH

# Parse with awk
awk '{print $7}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head -20
# Most requested URLs
```

---

## logger — Write to Syslog from Scripts

```bash
logger "My script started"                     # log with default settings
logger -p auth.warning "Suspicious activity"   # facility.severity
logger -t myscript "Backup completed"          # custom tag
logger -f /tmp/output.txt                      # log file contents
logger -s "Error occurred"                     # also print to stderr

# In scripts:
log() {
  logger -t "$(basename $0)" "$*"
}
log "Starting deployment phase 1"
```

---

## Lab Exercises

**Exercise 1**: Log analysis pipeline.
```bash
# Find all failed SSH logins in the last 24h
sudo grep "Failed password" /var/log/auth.log | \
  awk '{print $11}' | sort | uniq -c | sort -rn | head -10
```

**Exercise 2**: Set up a custom rsyslog rule.
```bash
# Log all auth messages to a dedicated file
echo 'auth,authpriv.* /var/log/my_auth.log' | sudo tee /etc/rsyslog.d/10-myauth.conf
sudo systemctl restart rsyslog
# Trigger an auth event:
sudo -l
sudo tail -f /var/log/my_auth.log
```

**Exercise 3**: Test logrotate.
```bash
sudo logrotate -d /etc/logrotate.d/nginx      # dry run
sudo logrotate -f /etc/logrotate.d/nginx      # force
ls -la /var/log/nginx/                         # see rotated files
```

**Exercise 4**: Send logs from script.
```bash
for i in {1..5}; do
  logger -t mytest -p local0.info "Test message $i"
done
sudo grep mytest /var/log/syslog | tail -10
```

**Exercise 5**: Real-time multi-file monitoring.
```bash
sudo tail -f /var/log/syslog /var/log/auth.log &
# trigger an event
sudo su -c "whoami"
# kill the tail
kill %1
```

---

## Gotchas / Traps
- `tail -f` stops following after log rotation; `tail -F` (capital F) reopens the file.
- rsyslog's `*.err` means err AND HIGHER (crit, alert, emerg). Use `*.=err` for ONLY err.
- Log files may be world-readable by default — check `/var/log/auth.log` permissions.
- `logrotate` runs from cron (usually daily at 6:25 AM via `/etc/cron.daily/logrotate`). Use `logrotate -f` to trigger manually.
- `systemd-journald` is in RAM by default on some systems — configure `Storage=persistent` in `/etc/systemd/journald.conf` to persist to disk.
- Large log files can fill `/var` — monitor with `df -h /var` and set logrotate size limits.
- `postrotate` scripts must signal the daemon to reopen log files, otherwise writes go to the rotated file.
