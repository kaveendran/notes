# 12 — Systemd and Services

## Theory

### What is systemd?
`systemd` is the init system and service manager for most modern Linux distributions. PID 1 is systemd.

It manages:
- Services (daemons)
- Mount points
- Devices
- Sockets
- Timers (cron replacement)
- Boot targets (runlevels)
- Logging (journald)

### Unit Types
| Extension | Purpose |
|-----------|---------|
| `.service` | A daemon/program |
| `.socket` | Socket activation |
| `.timer` | Scheduled tasks |
| `.mount` | Mount points |
| `.automount` | Auto-mount |
| `.target` | Group of units (like runlevels) |
| `.slice` | cgroup resource management |
| `.path` | Watch filesystem paths |

### Unit File Locations (priority order, lowest to highest)
```
/lib/systemd/system/          # Package-installed defaults
/etc/systemd/system/          # Admin overrides (highest priority)
/run/systemd/system/          # Runtime (non-persistent)
~/.config/systemd/user/       # Per-user services
```

---

## systemctl — Service Control

```bash
# Status
systemctl status nginx                  # detailed status + recent logs
systemctl is-active nginx               # just "active" or "inactive"
systemctl is-enabled nginx              # just "enabled" or "disabled"
systemctl is-failed nginx               # just "failed" or "active"

# Start / Stop / Restart
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx            # stop then start
sudo systemctl reload nginx             # reload config without restart (if supported)
sudo systemctl reload-or-restart nginx  # reload if possible, else restart

# Enable / Disable (auto-start on boot)
sudo systemctl enable nginx             # enable (create symlink)
sudo systemctl disable nginx            # disable
sudo systemctl enable --now nginx       # enable AND start immediately
sudo systemctl disable --now nginx      # disable AND stop immediately

# Mask / Unmask (completely prevent from starting)
sudo systemctl mask nginx               # cannot start at all
sudo systemctl unmask nginx

# List units
systemctl list-units                    # all active units
systemctl list-units --type=service    # only services
systemctl list-units --state=failed    # failed units
systemctl list-unit-files              # all installed unit files
systemctl list-unit-files --type=service
systemctl list-units --type=timer      # timers
systemctl list-dependencies nginx      # dependency tree
```

---

## Unit File Anatomy

### Service Unit
```ini
# /etc/systemd/system/myapp.service
[Unit]
Description=My Application
After=network.target postgresql.service
Requires=postgresql.service
Wants=redis.service

[Service]
Type=simple                      # simple | forking | oneshot | notify | dbus
User=myapp
Group=myapp
WorkingDirectory=/opt/myapp
ExecStart=/opt/myapp/bin/start
ExecStop=/opt/myapp/bin/stop
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure               # no | on-success | on-failure | always
RestartSec=5s
TimeoutStartSec=30s
TimeoutStopSec=10s
Environment=NODE_ENV=production
EnvironmentFile=/etc/myapp/env
StandardOutput=journal
StandardError=journal
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```

### Service Types
| Type | Behaviour |
|------|-----------|
| `simple` | Main process is ExecStart (default) |
| `forking` | Process forks to background; parent exits |
| `oneshot` | Short-lived; runs once and exits |
| `notify` | Like simple but sends sd_notify when ready |
| `idle` | Like simple but waits for all jobs to complete |

### Apply Changes to Unit File
```bash
sudo systemctl daemon-reload       # reload systemd's config (MUST after editing unit files)
sudo systemctl restart myapp       # then restart
```

---

## Overrides (Drop-In Files)

Instead of editing the original unit file:
```bash
sudo systemctl edit nginx           # create a drop-in override (recommended)
# Creates /etc/systemd/system/nginx.service.d/override.conf

# Or manually:
sudo mkdir -p /etc/systemd/system/nginx.service.d/
cat | sudo tee /etc/systemd/system/nginx.service.d/override.conf <<EOF
[Service]
Environment=NGINX_LOG_LEVEL=debug
LimitNOFILE=65536
EOF

sudo systemctl daemon-reload
sudo systemctl restart nginx

# View effective config (merged with overrides)
systemctl cat nginx
```

---

## Targets (Runlevels)

```bash
# Traditional runlevels → systemd targets
# 0 = poweroff.target
# 1 = rescue.target
# 3 = multi-user.target (no GUI)
# 5 = graphical.target
# 6 = reboot.target

systemctl get-default              # current default target
sudo systemctl set-default multi-user.target   # set default
sudo systemctl isolate rescue.target           # switch to rescue mode now
systemctl list-units --type=target            # all targets
```

---

## journalctl — Systemd Logs

```bash
# View logs
journalctl                              # all logs (oldest first)
journalctl -f                           # follow (like tail -f)
journalctl -n 100                       # last 100 lines
journalctl -r                           # reverse (newest first)
journalctl --since "2024-01-01"        # from date
journalctl --since "1 hour ago"         # relative
journalctl --until "2024-01-02 12:00"  # until time
journalctl --since "2024-01-01" --until "2024-01-02"

# Filter by unit
journalctl -u nginx                     # nginx service logs
journalctl -u nginx -f                  # follow nginx logs
journalctl -u nginx --since today       # today only
journalctl -u nginx -u php-fpm          # multiple units

# Filter by priority
journalctl -p err                       # errors only
journalctl -p warning..crit            # range of priorities
# Priorities: emerg alert crit err warning notice info debug

# Filter by process
journalctl _PID=1234                   # logs from specific PID
journalctl _UID=1001                   # from specific user
journalctl _SYSTEMD_UNIT=nginx.service # same as -u but exact match

# Kernel messages
journalctl -k                           # kernel messages only (dmesg equivalent)
journalctl -k --since today

# Output format
journalctl -o json                      # JSON output
journalctl -o json-pretty               # pretty JSON
journalctl -o short-iso                 # ISO timestamps
journalctl -o cat                       # message only

# Disk usage and cleanup
journalctl --disk-usage
sudo journalctl --vacuum-time=7d       # delete logs older than 7 days
sudo journalctl --vacuum-size=500M     # delete until under 500MB

# Journal configuration: /etc/systemd/journald.conf
SystemMaxUse=500M
MaxRetentionSec=30day
```

---

## Systemd Timers (Cron Replacement)

```bash
# Two files needed: .timer and .service

# /etc/systemd/system/backup.service
[Unit]
Description=Daily Backup

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh
User=root

# /etc/systemd/system/backup.timer
[Unit]
Description=Run backup daily

[Timer]
OnCalendar=daily                   # daily at midnight
OnCalendar=*-*-* 02:30:00         # every day at 2:30 AM
OnCalendar=Mon *-*-* 03:00:00     # every Monday at 3 AM
OnCalendar=*-*-1 00:00:00         # first of every month
OnBootSec=15min                    # 15 min after boot
OnUnitActiveSec=1h                 # every hour after last run
Persistent=true                    # run if missed (machine was off)

[Install]
WantedBy=timers.target

# Enable and start timer
sudo systemctl daemon-reload
sudo systemctl enable --now backup.timer

# List timers
systemctl list-timers
systemctl list-timers --all

# Manual trigger
sudo systemctl start backup.service    # run once now
```

---

## Boot Analysis

```bash
systemd-analyze                      # total boot time
systemd-analyze blame                # time per unit
systemd-analyze critical-chain       # critical path of boot
systemd-analyze plot > boot.svg      # SVG boot chart
```

---

## Lab Exercises

**Exercise 1**: Inspect a service.
```bash
systemctl status sshd
systemctl cat sshd
journalctl -u sshd --since "1 hour ago"
systemctl list-dependencies sshd
```

**Exercise 2**: Create a custom service.
```bash
cat | sudo tee /etc/systemd/system/hello.service <<EOF
[Unit]
Description=Hello World Service

[Service]
Type=oneshot
ExecStart=/bin/echo "Hello from systemd"
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl start hello
systemctl status hello
journalctl -u hello
```

**Exercise 3**: Create a timer.
```bash
cat | sudo tee /etc/systemd/system/hello.timer <<EOF
[Unit]
Description=Run Hello every minute

[Timer]
OnCalendar=minutely
Persistent=true

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now hello.timer
systemctl list-timers
journalctl -u hello -f
```

**Exercise 4**: Analyze boot performance.
```bash
systemd-analyze
systemd-analyze blame | head -20
systemd-analyze critical-chain
```

---

## Gotchas / Traps
- **Always run `systemctl daemon-reload`** after editing any unit file — without it, systemd uses the cached version.
- `systemctl restart` vs `reload`: restart kills and restarts; reload sends SIGHUP to reload config. Not all services support reload.
- `systemctl enable` does NOT start the service — use `--now` or `start` separately.
- `journalctl` without `sudo` only shows logs for your user — use `sudo` to see all.
- Masked units cannot be started even by root — unmask before starting.
- Timer `Persistent=true` runs missed jobs after reboot — omitting this means skipped runs are lost.
- `WantedBy=multi-user.target` is needed in `[Install]` section — without it, `enable` creates no symlink and the service won't auto-start.
- `Type=forking` requires `PIDFile=` to be set for systemd to track the process correctly.
