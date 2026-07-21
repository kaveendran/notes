# 01 — Kernel and Architecture

## Theory

### What is Linux?
Linux is a **monolithic, modular kernel** — the core layer between hardware and user programs. It manages:
- CPU scheduling
- Memory allocation
- Device I/O
- System calls

### Kernel Space vs User Space
```
+---------------------------+
|   User Space              |  ← your shell, apps, daemons
+---------------------------+
|   System Call Interface   |  ← read(), write(), open(), fork()
+---------------------------+
|   Kernel Space            |  ← scheduling, memory, drivers
+---------------------------+
|   Hardware                |  ← CPU, RAM, Disk, NIC
+---------------------------+
```

- **User space** processes run with restricted privileges (ring 3 on x86).
- **Kernel space** runs with full hardware access (ring 0).
- Programs cross the boundary via **system calls** (syscalls).

### Kernel Subsystems
| Subsystem | Role |
|-----------|------|
| Process Scheduler | Decides which process runs on which CPU core |
| Memory Manager | Virtual memory, paging, OOM killer |
| VFS (Virtual File System) | Abstraction over ext4, xfs, tmpfs, etc. |
| Network Stack | TCP/IP implementation |
| Device Drivers | Kernel modules for hardware |
| IPC | Pipes, signals, sockets, shared memory |

### Kernel Modules
Modules extend kernel functionality without recompiling.

```bash
lsmod                        # list loaded modules
modinfo <module>             # metadata about a module
modprobe <module>            # load module + dependencies
modprobe -r <module>         # unload module
insmod /path/to/module.ko    # load a specific .ko file (no dep resolution)
rmmod <module>               # remove module (no dep handling)
```

### Kernel Version
```bash
uname -r          # kernel release: 6.1.0-21-amd64
uname -a          # all: kernel + arch + hostname + date
cat /proc/version # same info from procfs
```

### /proc — Process and Kernel Info (Virtual FS)
```bash
cat /proc/cpuinfo         # CPU info (cores, model, MHz)
cat /proc/meminfo         # RAM breakdown
cat /proc/loadavg         # 1/5/15 min load averages
cat /proc/uptime          # seconds since boot
cat /proc/net/tcp         # active TCP connections (hex)
ls /proc/<PID>/           # per-process: fd, maps, status, cmdline
cat /proc/<PID>/cmdline   # command that launched process
cat /proc/<PID>/status    # memory, state, uid
```

### /sys — Hardware/Driver Tuning (sysfs)
```bash
ls /sys/class/net/          # network interfaces
cat /sys/class/net/eth0/speed
ls /sys/block/              # block devices
cat /sys/block/sda/queue/scheduler   # I/O scheduler
```

### sysctl — Runtime Kernel Parameters
```bash
sysctl -a                             # list all parameters
sysctl net.ipv4.ip_forward            # read one
sysctl -w net.ipv4.ip_forward=1      # set (non-persistent)
echo "net.ipv4.ip_forward=1" >> /etc/sysctl.conf
sysctl -p                             # reload from file (persistent)
```

---

## Key Commands Reference

| Command | Purpose |
|---------|---------|
| `uname -r` | Kernel version |
| `lsmod` | Loaded kernel modules |
| `modprobe` | Load/unload kernel modules |
| `sysctl` | Read/write kernel parameters |
| `cat /proc/cpuinfo` | CPU details |
| `cat /proc/meminfo` | Memory details |
| `dmesg` | Kernel ring buffer (boot messages, hardware events) |
| `dmesg -T` | Same with human timestamps |
| `dmesg --level=err` | Only errors |

---

## Lab Exercises

**Exercise 1**: Check your kernel version and architecture.
```bash
uname -r
uname -m
```

**Exercise 2**: Find how many CPU cores and how much total RAM.
```bash
nproc
grep -c ^processor /proc/cpuinfo
grep MemTotal /proc/meminfo
```

**Exercise 3**: List all loaded kernel modules and find the one for your filesystem.
```bash
lsmod | grep ext4
# or
lsmod | grep xfs
```

**Exercise 4**: Enable IP forwarding temporarily, then make it permanent.
```bash
sysctl net.ipv4.ip_forward                     # check current
sudo sysctl -w net.ipv4.ip_forward=1          # enable now
sudo sh -c 'echo "net.ipv4.ip_forward=1" >> /etc/sysctl.conf'
sudo sysctl -p                                  # apply
```

**Exercise 5**: View kernel boot messages and filter for errors.
```bash
dmesg -T | grep -i error
dmesg -T | grep -i fail
```

---

## Gotchas / Traps
- `modprobe` resolves dependencies; `insmod` does not — always prefer `modprobe` in scripts.
- `/proc` is not a real filesystem — reads are live kernel data, writes to some files change kernel behaviour.
- `sysctl -w` changes are lost on reboot. Always persist to `/etc/sysctl.d/99-custom.conf`.
- `dmesg` output may wrap timestamps incorrectly on older kernels — use `dmesg -T` or `journalctl -k`.
