# 15 — Performance and Monitoring

## Theory

### The Four Resources to Monitor
1. **CPU**: utilization, load average, scheduling
2. **Memory**: usage, swap, cache
3. **Disk I/O**: throughput, latency, queue depth
4. **Network**: bandwidth, packet rates, errors

### Load Average
Load average = average number of processes in the run queue (running or waiting for CPU).

```
load average: 1.25, 0.87, 0.65
              1min  5min  15min
```
- Values **relative to CPU core count**: load of 4.0 on a 4-core machine = 100% utilisation
- Rising 1-min vs falling 15-min = load increasing
- `top`, `uptime`, `cat /proc/loadavg` show it

---

## CPU Monitoring

```bash
top                              # live process + CPU summary
htop                             # colorized, interactive
mpstat 1                         # per-CPU utilization (sysstat)
mpstat -P ALL 1                  # per-core breakdown
sar -u 1 10                      # CPU usage every 1s, 10 times (historical with sar)

uptime                           # load average + uptime
cat /proc/loadavg                # raw load average
nproc                            # CPU core count
lscpu                            # CPU architecture info
lscpu | grep "CPU(s):"

# CPU frequency scaling
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
cpupower frequency-info          # current governor and freq
```

### Understanding top Output
```
top - 14:30:01 up 2 days, 3:22,  2 users,  load average: 0.32, 0.28, 0.25
Tasks: 152 total,   1 running, 151 sleeping,   0 stopped,   0 zombie
%Cpu(s):  5.2 us,  1.1 sy,  0.0 ni, 93.1 id,  0.3 wa,  0.0 hi,  0.2 si
MiB Mem :  7974.2 total,  3125.8 free,  2184.3 used,  2664.1 buff/cache
MiB Swap:  2048.0 total,  2048.0 free,     0.0 used.  5470.5 avail Mem

# CPU line:
# us = user space
# sy = kernel/system
# ni = nice (low-priority user)
# id = idle
# wa = wait for I/O (high = disk bottleneck)
# hi = hardware interrupts
# si = software interrupts
# st = steal time (hypervisor took CPU)
```

---

## Memory Monitoring

```bash
free -h                          # RAM and swap usage
free -h -s 2                     # refresh every 2s
cat /proc/meminfo                # detailed breakdown

vmstat 1 10                      # virtual memory stats every 1s
# si/so columns = swap in/out (non-zero = swapping = bad)

# Memory columns in vmstat:
# swpd  = virtual memory used
# free  = idle memory
# buff  = buffer memory
# cache = cache memory (can be reclaimed)
# si    = swap in (pages/s from disk)
# so    = swap out (pages/s to disk)

# Cache/Buffer explained:
# "used" in free includes buff/cache — it's not actually unavailable
# "available" is how much is actually free + reclaimable

# Find memory hogs
ps aux --sort=-%mem | head -10
ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%mem | head -10

# OOM killer activity
dmesg | grep -i "oom\|killed"
journalctl -k | grep -i "oom\|killed"
```

---

## Disk I/O Monitoring

```bash
iostat                           # summary
iostat -x 1 10                   # extended stats every 1s
# Key columns:
# r/s, w/s = reads/writes per second
# rMB/s, wMB/s = throughput
# await = avg wait time (ms) — high = disk bottleneck
# %util = device utilization (100% = saturated)

iotop                            # top-like per-process I/O (needs root)
iotop -o                         # only show processes doing I/O

# Block device stats
cat /sys/block/sda/stat          # raw block device counters
cat /proc/diskstats              # all disk stats

# I/O scheduler
cat /sys/block/sda/queue/scheduler
# Options: mq-deadline, kyber, bfq, none
echo "mq-deadline" | sudo tee /sys/block/sda/queue/scheduler

# Disk latency test
sudo dd if=/dev/zero of=/tmp/testfile bs=1M count=1000 oflag=sync
sudo hdparm -tT /dev/sda        # disk read speed test
```

---

## Network Monitoring

```bash
# Interface statistics
ip -s link show eth0             # packets, bytes, errors, drops
ifstat                           # bandwidth per interface (install separately)
nload eth0                       # visual bandwidth meter
nethogs                          # per-process network usage (like iotop for net)
iftop                            # top-like for network

# Connection statistics
ss -s                            # summary: established, time-wait, etc.
netstat -i                       # interface statistics
cat /proc/net/dev                # raw interface counters

# Bandwidth test
iperf3 -s                       # start server (on another machine)
iperf3 -c server_ip             # client: test to server
iperf3 -c server_ip -P 4        # 4 parallel streams

# DNS timing
time dig google.com
dig +stats google.com
```

---

## System-Wide Statistics (sar)

`sar` is part of sysstat — it collects and reports system statistics.

```bash
sudo apt install sysstat
sudo systemctl enable --now sysstat   # enable collection

# Reports
sar -u 1 10              # CPU: every 1s, 10 samples
sar -r 1 10              # memory
sar -b 1 10              # I/O
sar -n DEV 1 10          # network
sar -q 1 10              # load average / run queue

# Historical reports (yesterday, previous hours)
sar -u                   # today's CPU summary
sar -u -f /var/log/sysstat/sa$(date -d yesterday +%d)  # yesterday
sar -u 1 10 -s 10:00:00 -e 12:00:00   # time range
```

---

## strace and ltrace — System Call Tracing

```bash
# strace: trace system calls made by a process
strace ls                        # trace ls command
strace -p 1234                   # attach to running process
strace -c ls                     # count calls (summary)
strace -e open,read ls           # filter to specific syscalls
strace -o trace.txt ls           # write to file
strace -f -p 1234                # follow forks (child processes too)
strace -T ls                     # show time spent in each syscall

# ltrace: trace library function calls
ltrace ls
ltrace -p 1234                   # attach to running process

# Use cases:
# - "Why is my program slow?" — strace -T
# - "What files is it opening?" — strace -e openat
# - "Why is it failing?" — strace 2>&1 | grep -i error
```

---

## perf — Performance Profiling

```bash
sudo apt install linux-perf

# CPU profiling
sudo perf top                    # live top-like profiler (like vtop)
sudo perf stat ls                # stats for one command
sudo perf record -g ./myprogram  # record profile data
sudo perf report                  # interactive report
sudo perf script                  # raw trace output

# Count hardware events
sudo perf stat -e cache-misses,cache-references ls
sudo perf stat -e cpu-cycles,instructions ls

# Flamegraph (install separately)
sudo perf record -g -p 1234 sleep 30
sudo perf script | stackcollapse-perf.pl | flamegraph.pl > flame.svg
```

---

## Troubleshooting Performance — Methodology

```
1. Is it CPU?     → top, mpstat, sar -u
2. Is it Memory?  → free, vmstat (si/so), sar -r
3. Is it Disk?    → iostat -x (%util, await), iotop
4. Is it Network? → ss -s, iftop, nethogs
5. Which process? → top (sorted by CPU/mem), iotop
6. What is it doing? → strace -p PID, lsof -p PID
7. Is it syscalls? → perf top, strace -c
```

---

## Lab Exercises

**Exercise 1**: CPU and load analysis.
```bash
uptime
mpstat -P ALL 1 5
top -bn1 | head -20
```

**Exercise 2**: Memory deep dive.
```bash
free -h
cat /proc/meminfo | grep -E "MemTotal|MemFree|MemAvailable|Cached|SwapTotal|SwapFree"
vmstat 1 5
```

**Exercise 3**: Identify disk I/O bottleneck.
```bash
iostat -x 1 10
# Stress disk: dd if=/dev/urandom of=/tmp/test bs=1M count=500 &
# Then watch iostat again
rm /tmp/test
```

**Exercise 4**: Trace what a command does.
```bash
strace -e openat ls /etc 2>&1 | head -20   # which files does ls open?
strace -c df 2>&1                            # how many syscalls?
```

**Exercise 5**: Find memory-hungry processes.
```bash
ps -eo pid,ppid,cmd,%mem --sort=-%mem | head -10
cat /proc/$(pgrep sshd | head -1)/status | grep VmRSS
```

---

## Gotchas / Traps
- **`free` "used" includes cache** — don't panic. `available` is the real free memory.
- **High `wa` (wait) in top** = disk I/O bottleneck — check `iostat` for the culprit device.
- **Load average > CPU count** means the system is overloaded. Load of 2 on 8 cores = fine. Load of 16 on 4 cores = problem.
- `strace -p` on a multithreaded process only traces one thread — use `-f` to follow all.
- `sar` requires `sysstat` service to be running to collect historical data — enable it at install.
- `iotop` shows current I/O rates; `iostat -x` shows device-level stats — both are needed.
- `%util` in `iostat` at 100% means the device is saturated — but for SSDs, latency matters more than %util (SSDs can queue I/O).
