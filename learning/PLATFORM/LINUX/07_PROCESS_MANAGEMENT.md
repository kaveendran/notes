# 07 — Process Management

## Theory

### What is a Process?
A **process** is a running instance of a program. Each has:
- **PID** (Process ID) — unique identifier
- **PPID** (Parent PID) — who spawned it
- **UID/GID** — which user/group it runs as
- **File descriptors** — open files, sockets
- **Memory space** — virtual address space
- **CPU state** — registers, program counter

### Process States
| State | Symbol | Meaning |
|-------|--------|---------|
| Running | R | On CPU or in run queue |
| Sleeping | S | Waiting for event (interruptible) |
| Uninterruptible Sleep | D | Waiting for I/O (cannot be killed!) |
| Stopped | T | Paused by SIGSTOP or debugger |
| Zombie | Z | Finished but parent hasn't called wait() |

### Process Hierarchy
Every process has a parent. PID 1 (init/systemd) is the ancestor of all.
```
systemd (1)
├── sshd (234)
│   └── bash (891)  ← your shell
│       └── ps (1042)  ← command you ran
└── nginx (300)
    ├── nginx worker (301)
    └── nginx worker (302)
```

### fork() and exec()
- `fork()`: creates a copy of the current process
- `exec()`: replaces process image with a new program
- Shell runs: `fork()` → child calls `exec()` → parent `wait()`s

---

## Viewing Processes

### ps — Process Snapshot
```bash
ps                           # current terminal's processes
ps aux                       # ALL processes, all users (BSD style)
ps -ef                       # full format (POSIX style)
ps -u alice                  # processes owned by alice
ps -p 1234                   # info about specific PID
ps --sort=-pcpu | head -10  # top CPU consumers
ps --sort=-rss | head -10   # top memory consumers
ps -eo pid,ppid,cmd,%cpu,%mem --sort=-%cpu | head

# Process tree
ps -ejH                      # process tree (text)
pstree                       # ASCII tree view
pstree -p                    # with PIDs
pstree alice                 # tree for specific user
```

### top — Live Process Monitor
```bash
top                  # interactive, refreshes every 3s

# Inside top:
# q = quit
# k = kill process (enter PID)
# r = renice (change priority)
# M = sort by memory
# P = sort by CPU
# 1 = per-CPU breakdown
# u = filter by user
# f = select fields
# < > = change sort column
```

### htop — Better top (install separately)
```bash
htop                 # colorized, mouse support, process tree
# F5 = tree view, F9 = kill, F6 = sort, F4 = filter
```

### Other Monitoring Tools
```bash
pidstat 1             # per-process CPU/IO stats (from sysstat)
atop                  # full system stats with process detail
glances               # all-in-one system monitor
```

---

## Process Lookup

```bash
pgrep nginx              # find PIDs by name
pgrep -u alice           # find PIDs by user
pgrep -a nginx           # include command line
pgrep -l nginx           # include name

pidof nginx              # PIDs of nginx (all instances)

lsof                     # list open files by all processes
lsof -p 1234             # files opened by PID 1234
lsof -u alice            # files opened by user alice
lsof /var/log/syslog     # who has this file open
lsof -i :80              # who is listening on port 80
lsof -i TCP              # all TCP connections
```

---

## Signals

Signals are messages sent to processes to change their behavior.

| Signal | Number | Default Action | Common Use |
|--------|--------|---------------|------------|
| SIGHUP | 1 | Terminate | Reload config (daemons) |
| SIGINT | 2 | Terminate | Ctrl+C |
| SIGQUIT | 3 | Core dump | Ctrl+\ |
| SIGKILL | 9 | Terminate | Force kill (cannot be caught) |
| SIGTERM | 15 | Terminate | Graceful shutdown (default kill) |
| SIGSTOP | 19 | Stop | Pause process (cannot be caught) |
| SIGCONT | 18 | Continue | Resume stopped process |
| SIGUSR1 | 10 | Terminate | Custom (e.g., nginx log reopen) |
| SIGUSR2 | 12 | Terminate | Custom |

```bash
kill 1234               # send SIGTERM (15) to PID 1234
kill -9 1234            # send SIGKILL to PID 1234
kill -SIGHUP 1234       # send SIGHUP by name
kill -l                 # list all signals

pkill nginx             # kill by name (SIGTERM)
pkill -9 nginx          # force kill by name
pkill -u alice          # kill all of alice's processes
killall nginx           # kill all processes named nginx
```

### When to use SIGKILL (9)
Only use `-9` when SIGTERM (15) fails. SIGKILL cannot be caught or ignored — the kernel kills the process immediately without cleanup. This can leave files corrupted or locks held.

---

## Jobs — Background/Foreground

```bash
command &              # run in background
Ctrl+Z                 # suspend foreground job → sends SIGSTOP

jobs                   # list background/stopped jobs
jobs -l                # include PIDs

fg                     # bring last job to foreground
fg %1                  # bring job 1 to foreground
fg %nginx              # bring job named nginx to foreground

bg                     # resume last stopped job in background
bg %2                  # resume job 2 in background

disown                 # detach job from shell (won't die when shell exits)
disown %1              # detach job 1
nohup command &        # run immune to HUP signal, output to nohup.out
```

### Keep processes running after logout
```bash
nohup ./long_script.sh &
screen -S mysession    # terminal multiplexer (detach with Ctrl+A D)
tmux new -s mysession  # modern alternative to screen
```

---

## Process Priority (nice / renice)

Priority range: -20 (highest) to 19 (lowest). Default is 0.
Only root can set negative (high priority) values.

```bash
nice -n 10 make                # start process with nice 10
nice -n -5 make                # start with high priority (needs root)
sudo nice -n -20 critical_job

renice 15 -p 1234              # change priority of running process
renice 5 -u alice              # change priority of all alice's processes
sudo renice -10 -p 1234        # raise priority (needs root)

# View priority in ps
ps -eo pid,ni,cmd              # NI = nice value
```

---

## Process Limits (ulimit)

```bash
ulimit -a                      # show all limits
ulimit -n                      # max open files
ulimit -u                      # max processes
ulimit -n 65536                # set open file limit (current session)

# Persistent: /etc/security/limits.conf
# username  soft  nofile  10000
# username  hard  nofile  65536
# *         soft  core    unlimited
```

---

## /proc Filesystem for Processes

```bash
ls /proc/1234/               # directory for PID 1234
cat /proc/1234/cmdline       # command + args (null-separated)
cat /proc/1234/status        # state, memory, uid
cat /proc/1234/fd/           # open file descriptors
cat /proc/1234/maps          # memory map
cat /proc/1234/net/tcp       # network connections
cat /proc/1234/cwd           # symlink to working directory
cat /proc/1234/exe           # symlink to executable
```

---

## Lab Exercises

**Exercise 1**: Explore process tree.
```bash
pstree -p
ps -ejH | grep sshd
```

**Exercise 2**: Background jobs.
```bash
sleep 60 &
sleep 120 &
jobs -l
fg %1         # bring first to foreground
Ctrl+Z        # suspend it
bg            # resume in background
kill %2       # kill second sleep
```

**Exercise 3**: Find what's using CPU.
```bash
ps -eo pid,ppid,cmd,%cpu,%mem --sort=-%cpu | head -15
```

**Exercise 4**: Find process holding a port.
```bash
lsof -i :22         # who is listening on SSH port
lsof -i :80         # webserver
ss -tlnp | grep :80  # faster alternative
```

**Exercise 5**: Simulate and clean zombie processes.
```bash
# This is educational — understand zombie concept
ps aux | grep Z     # find zombies (state = Z)
# Zombies are cleaned by killing their PARENT process
# or they disappear when parent calls wait()
```

---

## Gotchas / Traps
- `kill -9` cannot be caught — the process has no chance to clean up. Use SIGTERM first, wait, then SIGKILL.
- A zombie process is NOT killed by `kill -9` — it's already dead, waiting for parent to reap it.
- `D` state (uninterruptible sleep) processes CANNOT be killed — they're waiting for I/O to complete (usually disk or NFS).
- `nice` lowers priority (higher nice value = less CPU). People confuse "nice value" direction.
- `pgrep` matches partial names by default — use `pgrep -x nginx` for exact match.
- Running `kill 0` sends signal to ALL processes in the same process group — dangerous in scripts.
- `disown` only detaches job tracking; use `nohup` to also ignore SIGHUP.
