# 17 — Cron and Scheduling

## Theory

### Scheduling Tools Overview
| Tool | Use Case |
|------|---------|
| `cron` | Recurring scheduled jobs |
| `at` | One-time scheduled jobs |
| `anacron` | Like cron but for systems not on 24/7 |
| `systemd timers` | Modern replacement (see Module 12) |
| `fcron` | Combines cron + anacron |

---

## cron

### Crontab Format
```
# ┌───────────── minute (0-59)
# │ ┌───────────── hour (0-23)
# │ │ ┌───────────── day of month (1-31)
# │ │ │ ┌───────────── month (1-12 or jan-dec)
# │ │ │ │ ┌───────────── day of week (0-7, 0 and 7 = Sunday)
# │ │ │ │ │
# * * * * * command
```

### Crontab Examples
```
# Every minute
* * * * * /usr/local/bin/heartbeat.sh

# Every 5 minutes
*/5 * * * * /usr/local/bin/check.sh

# Every hour at :30
30 * * * * /usr/local/bin/hourly.sh

# Every day at 2:30 AM
30 2 * * * /usr/local/bin/backup.sh

# Every Monday at 3 AM
0 3 * * 1 /usr/local/bin/weekly_report.sh

# First day of every month at midnight
0 0 1 * * /usr/local/bin/monthly.sh

# Every weekday at 9 AM
0 9 * * 1-5 /usr/local/bin/workday.sh

# Multiple values: 9 AM and 5 PM
0 9,17 * * * /usr/local/bin/twice_daily.sh

# Every 15 minutes between 9 AM and 5 PM on weekdays
*/15 9-17 * * 1-5 /usr/local/bin/poll.sh

# Special strings
@reboot     /usr/local/bin/startup.sh    # on every reboot
@yearly     /usr/local/bin/annual.sh     # once a year (= 0 0 1 1 *)
@monthly    /usr/local/bin/monthly.sh    # once a month
@weekly     /usr/local/bin/weekly.sh     # once a week (Sunday midnight)
@daily      /usr/local/bin/daily.sh      # once a day (midnight)
@hourly     /usr/local/bin/hourly.sh     # once an hour
```

### Managing Crontabs
```bash
crontab -e              # edit your crontab (opens in $EDITOR)
crontab -l              # list your crontab
crontab -r              # REMOVE entire crontab (careful!)
crontab -u alice -e     # edit alice's crontab (as root)
crontab -u alice -l     # list alice's crontab
crontab -u alice -r     # remove alice's crontab

# System-wide crontabs
cat /etc/crontab        # system crontab (has username field)
ls /etc/cron.d/         # drop-in crontabs
ls /etc/cron.hourly/    # scripts run hourly
ls /etc/cron.daily/     # scripts run daily
ls /etc/cron.weekly/    # scripts run weekly
ls /etc/cron.monthly/   # scripts run monthly
```

### /etc/crontab format (extra USER field)
```
# m  h  dom  mon  dow  USER    command
30   2  *    *    *    root    /usr/local/bin/backup.sh
*/5  *  *    *    *    www-data /usr/local/bin/check.sh
```

### Cron Environment
Cron runs in a minimal environment — different from your login shell:
```bash
# Add this to crontab to debug environment:
* * * * * env > /tmp/cron_env.txt

# Common fixes:
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
SHELL=/bin/bash
MAILTO=admin@example.com   # send output/errors here (empty = discard)

# Or source profile in each job:
* * * * * source /etc/profile; /usr/local/bin/script.sh
# Or use full paths everywhere (preferred):
* * * * * /usr/bin/python3 /opt/myapp/script.py
```

### Capturing Cron Output
```bash
# Send stdout+stderr to a log file
30 2 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1

# Discard output (silent cron)
30 2 * * * /usr/local/bin/backup.sh > /dev/null 2>&1

# Timestamp the log
30 2 * * * echo "[$(date)] Starting" >> /var/log/backup.log && /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1
```

---

## at — One-Time Jobs

```bash
# Schedule a job
at 14:30                          # at 2:30 PM today (then enter commands, Ctrl+D)
at 14:30 tomorrow
at 14:30 Jul 25
at now + 2 hours
at now + 30 minutes

echo "/usr/local/bin/deploy.sh" | at 3:00 AM tomorrow
echo "/usr/local/bin/script.sh" | at now + 1 hour

# Manage at jobs
atq                               # list pending jobs (same as at -l)
at -l                             # list pending jobs
atrm 3                            # remove job number 3 (from atq)
at -c 3                           # show job 3's content

# Run at system (atd daemon must be running)
sudo systemctl status atd
sudo systemctl enable --now atd
```

---

## anacron

`anacron` runs jobs that may have been missed (system was off). It doesn't use time-of-day scheduling — it tracks last-run date.

```bash
cat /etc/anacrontab

# Format: period  delay  job-id  command
# period: days between runs
# delay: minutes to wait after startup before running

1       5    cron.daily    run-parts /etc/cron.daily
7       10   cron.weekly   run-parts /etc/cron.weekly
@monthly 15  cron.monthly  run-parts /etc/cron.monthly

# Manual run
sudo anacron -f -n              # force run all jobs now
sudo anacron -f -n -t /etc/anacrontab  # specific config

# Check timestamps
cat /var/spool/anacron/cron.daily    # date of last run
```

---

## Best Practices for Cron Scripts

### Script Template
```bash
#!/bin/bash
set -euo pipefail

SCRIPT_NAME=$(basename "$0")
LOG_FILE="/var/log/${SCRIPT_NAME%.sh}.log"
LOCK_FILE="/var/run/${SCRIPT_NAME%.sh}.lock"

# Lock to prevent concurrent runs
exec 9>"$LOCK_FILE"
flock -n 9 || { echo "Already running" >&2; exit 1; }

# Logging function
log() {
  echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" >> "$LOG_FILE"
}

trap 'log "DONE (exit $?)"' EXIT

log "Starting $SCRIPT_NAME"

# --- Your actual work here ---
log "Task completed"
```

### Cron Reliability Patterns
```bash
# Test job will succeed before scheduling:
/path/to/script.sh && echo "OK"

# Prevent email spam on success, only email on failure:
30 2 * * * /usr/local/bin/backup.sh > /dev/null
# (MAILTO= set, but log to file; only errors will be non-zero exit which sends mail)

# Use flock for distributed lock (shared filesystem):
30 2 * * * /usr/bin/flock -n /var/lock/backup.lock /usr/local/bin/backup.sh

# Run as specific user in /etc/cron.d/:
30 2 * * * alice /usr/local/bin/backup.sh
```

---

## Debugging Cron Issues

```bash
# Check cron is running
systemctl status cron         # Debian
systemctl status crond        # RHEL

# Check cron logs
grep CRON /var/log/syslog
journalctl -u cron
grep cron /var/log/messages   # RHEL

# Test script manually as cron would run it:
sudo -u www-data /bin/bash -c "export HOME=/var/www; /usr/local/bin/script.sh"

# Simulate minimal cron environment:
env -i HOME=/root PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin /bin/bash -c "your_command"
```

---

## Lab Exercises

**Exercise 1**: Create a basic crontab.
```bash
crontab -e
# Add:
# */2 * * * * echo "[$(date)] heartbeat" >> /tmp/cron_test.log
# Save and exit. Wait 2 minutes:
tail -f /tmp/cron_test.log
```

**Exercise 2**: Schedule a one-time job with at.
```bash
echo "touch /tmp/at_test_$(date +%s)" | at now + 1 minute
atq                    # verify it's queued
# After 1 minute:
ls /tmp/at_test_*
```

**Exercise 3**: Debug cron environment.
```bash
crontab -e
# Add:
# * * * * * env > /tmp/cron_env.txt 2>&1
# Then check:
cat /tmp/cron_env.txt
# Compare to your login env:
env | sort > /tmp/login_env.txt
diff /tmp/cron_env.txt /tmp/login_env.txt
```

**Exercise 4**: System-wide cron job.
```bash
cat | sudo tee /etc/cron.d/myapp <<EOF
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

# Check disk every 5 min
*/5 * * * * root df -h >> /var/log/disk_check.log 2>&1
EOF
```

---

## Gotchas / Traps
- `crontab -r` (remove) vs `crontab -e` (edit) — `-r` without thinking is devastating.
- Cron's `PATH` is minimal — always use absolute paths for commands.
- Cron does NOT source `~/.bashrc` or `~/.bash_profile` — set `SHELL`, `PATH`, `HOME` in the crontab.
- `%` in crontab commands is interpreted as newline — escape it: `date +\%Y\%m\%d`.
- Day-of-month and day-of-week: when BOTH are specified (not `*`), cron runs if EITHER matches (OR logic, not AND).
- At scheduled time, cron emails output to the user if `MAILTO` is set; empty output = no email.
- `at` requires `atd` service to be running; it may be disabled by default.
- Cron jobs inherit permissions of the crontab owner, not the script — set file ownership carefully.
