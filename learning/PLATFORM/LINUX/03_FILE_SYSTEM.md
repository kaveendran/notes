# 03 — File System

## Theory

### Linux Filesystem Hierarchy Standard (FHS)
Everything is a file in Linux. The tree starts at `/` (root).

```
/
├── bin/        Essential user binaries (ls, cp, bash) — symlink to /usr/bin on modern systems
├── sbin/       System binaries (fdisk, mount) — symlink to /usr/sbin
├── boot/       Kernel, GRUB bootloader files
├── dev/        Device files (sda, null, tty, random)
├── etc/        System-wide config files (no binaries)
├── home/       User home directories (/home/alice)
├── lib/        Shared libraries — symlink to /usr/lib
├── media/      Mount points for removable media
├── mnt/        Temporary mount points
├── opt/        Third-party software (manually installed)
├── proc/       Virtual FS: kernel/process information
├── root/       Home directory for root user
├── run/        Runtime data (PIDs, sockets) — cleared on boot
├── srv/        Data served by the system (web, ftp)
├── sys/        Virtual FS: kernel device tree (sysfs)
├── tmp/        Temporary files (world-writable, cleared on boot)
├── usr/        Secondary hierarchy: user programs, libraries, docs
│   ├── bin/    Most user commands
│   ├── lib/    Libraries
│   ├── local/  Locally compiled software
│   └── share/  Architecture-independent data (man pages)
└── var/        Variable data: logs, mail, databases, spool
    ├── log/
    ├── cache/
    └── spool/
```

### Filesystem Types
| Type | Use Case |
|------|---------|
| ext4 | Default on Debian/Ubuntu; journaling |
| xfs | Default on RHEL/CentOS; high performance |
| btrfs | Copy-on-write; snapshots; not default yet |
| tmpfs | RAM-backed; used for /tmp, /run |
| vfat | FAT32; USB drives, EFI partition |
| nfs | Network filesystem |
| overlay | Used by Docker containers |

### Inodes
An **inode** stores metadata about a file (not the filename):
- Permissions, owner, group
- Timestamps (atime, mtime, ctime)
- File size
- Pointers to data blocks on disk

The **directory** maps names → inode numbers.

```bash
ls -li /etc/passwd        # show inode number (first column)
stat /etc/passwd          # full inode metadata
df -i                     # inode usage per filesystem
```

### Hard Links vs Soft Links (Symlinks)
| | Hard Link | Soft Link |
|--|-----------|-----------|
| Points to | inode (data) | filename/path |
| Cross-filesystem | No | Yes |
| Works after original deleted | Yes | No (dangling) |
| Works for directories | No | Yes |

```bash
ln file1 hardlink1            # create hard link
ln -s /etc/nginx/nginx.conf /etc/nginx/conf    # symlink
ls -la                        # see symlinks with -> arrow
readlink -f symlink           # resolve to real path
```

### File Types
```bash
ls -l /dev/
# first character of permissions:
# - = regular file
# d = directory
# l = symlink
# b = block device (sda)
# c = character device (tty)
# p = named pipe (FIFO)
# s = socket

file /bin/bash        # determine file type by content
file /etc/passwd
```

---

## Commands Reference

### Checking Filesystem
```bash
df -h                         # disk usage by filesystem (human-readable)
df -hT                        # include filesystem type
du -sh /var/log               # total size of directory
du -sh /var/log/*             # size of each item inside
du -sh * | sort -h            # sorted by size
ncdu /                        # interactive disk usage (install ncdu)

lsblk                         # block devices tree
lsblk -f                      # include filesystem type and UUID
blkid                         # UUIDs and filesystem types
fdisk -l                      # partition table (requires root)
```

### Filesystem Operations
```bash
mkfs.ext4 /dev/sdb1           # format partition as ext4
mkfs.xfs /dev/sdb1            # format as xfs
tune2fs -l /dev/sda1          # ext4 metadata
xfs_info /dev/sda1            # xfs metadata

mount /dev/sdb1 /mnt/data             # mount device
mount -t nfs server:/share /mnt/nfs  # mount NFS
mount -o ro /dev/sdb1 /mnt/data      # mount read-only
umount /mnt/data                       # unmount
umount -l /mnt/data                    # lazy unmount (when busy)

# Persistent mounts: /etc/fstab
# Format: <device> <mountpoint> <type> <options> <dump> <pass>
UUID=abc123  /data  ext4  defaults  0  2
```

### Finding Mounts
```bash
mount                         # list all mounts
cat /proc/mounts              # same from kernel
findmnt                       # tree view of mounts
findmnt /var                  # what is mounted at /var?
```

---

## Lab Exercises

**Exercise 1**: Inspect your filesystem layout.
```bash
df -hT
lsblk -f
```

**Exercise 2**: Examine inode information.
```bash
ls -li /etc/hosts
stat /etc/hosts
# Note: inode number, link count, timestamps (atime/mtime/ctime)
```

**Exercise 3**: Create and compare hard link vs symlink.
```bash
echo "original content" > /tmp/orig.txt
ln /tmp/orig.txt /tmp/hardlink.txt
ln -s /tmp/orig.txt /tmp/softlink.txt

ls -li /tmp/orig.txt /tmp/hardlink.txt /tmp/softlink.txt
# Hard link has same inode number as original
# Soft link has different inode + shows -> arrow

rm /tmp/orig.txt
cat /tmp/hardlink.txt    # still works (same inode)
cat /tmp/softlink.txt    # FAILS: dangling symlink
```

**Exercise 4**: Find the biggest directories consuming disk.
```bash
sudo du -sh /var/log/* | sort -rh | head -10
```

**Exercise 5**: Check inode exhaustion (can cause "no space" even with free disk).
```bash
df -i
# If IUse% is 100%, filesystem is out of inodes
```

---

## Gotchas / Traps
- **Inode exhaustion**: A filesystem can run out of inodes while still having free disk space. `df -i` will show this; `df -h` won't.
- **Unmounting a busy filesystem**: Use `lsof +D /mnt/path` to find which process holds a file open, then kill it before `umount`.
- `atime` (access time) causes writes on every read — many sysadmins mount with `noatime` to reduce I/O.
- `/tmp` may be `tmpfs` (RAM-backed) — do NOT store large files there; check with `df -hT /tmp`.
- Hard links across filesystems are forbidden — use symlinks instead.
- Deleting a file only removes the directory entry; data is freed when the last hard link AND last open file descriptor is gone.
