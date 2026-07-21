# 20 — Disaster Recovery

## Theory

### The 3-2-1 Backup Rule
- **3** copies of data
- **2** different storage types (local + external/cloud)
- **1** offsite copy

### Recovery Objectives
- **RTO** (Recovery Time Objective): how long the system can be down
- **RPO** (Recovery Point Objective): how much data loss is acceptable

### Types of Backup
| Type | Description | Space | Speed |
|------|-------------|-------|-------|
| Full | Everything | High | Slow |
| Incremental | Changes since last backup | Low | Fast |
| Differential | Changes since last full | Medium | Medium |
| Snapshot | Point-in-time filesystem copy | Low (CoW) | Instant |

---

## Filesystem Check and Repair

### fsck
```bash
# ONLY run on UNMOUNTED filesystem
sudo umount /dev/sdb1
sudo fsck /dev/sdb1                  # check
sudo fsck -y /dev/sdb1              # auto-yes to fixes
sudo fsck -n /dev/sdb1              # dry run (no changes)
sudo fsck -f /dev/sdb1              # force check even if clean

# ext4 specific
sudo e2fsck -f /dev/sdb1            # force check
sudo e2fsck -p /dev/sdb1            # auto-repair non-destructive
sudo e2fsck -y /dev/sdb1            # auto-repair all

# XFS
sudo xfs_repair /dev/sdb1           # repair
sudo xfs_repair -n /dev/sdb1        # dry run

# Check root filesystem on next boot
sudo touch /forcefsck               # Debian (older)
sudo tune2fs -C 1000 /dev/sda1     # force check after 1000 mounts
sudo shutdown -rF now               # force fsck on reboot (RHEL)
```

### Force fsck on Root (can't unmount root)
```bash
# Debian/Ubuntu: create /forcefsck
sudo touch /forcefsck
sudo reboot

# OR: pass fsck via kernel parameter at GRUB
# add: fsck.mode=force to GRUB linux line
```

---

## Backup Tools

### rsync — Incremental File Sync
```bash
# Basic sync
rsync -av /source/ /destination/            # archive + verbose
rsync -avz /source/ user@host:/dest/        # over SSH, compressed
rsync -avz --delete /source/ /dest/         # mirror (delete removed files)
rsync -avz --exclude='*.log' /source/ /dest/
rsync -avz --exclude-from='/etc/rsync_exclude.txt' /source/ /dest/
rsync -avz --dry-run /source/ /dest/        # simulate only

# Common options
# -a = archive (recursive, preserve permissions, timestamps, symlinks, owner)
# -v = verbose
# -z = compress
# -P = show progress + partial transfers
# --delete = remove files from dest that don't exist in source
# --checksum = use checksums instead of timestamps
# -n / --dry-run = simulate
# --bwlimit=1000 = limit to 1MB/s

# Backup script pattern
rsync -avz --delete \
  --exclude='.cache' \
  --exclude='*.tmp' \
  --log-file=/var/log/rsync_backup.log \
  /home/ /backup/home/

# Remote backup over SSH
rsync -avz -e "ssh -p 2222 -i /root/.ssh/backup_key" \
  /etc/ backup-server:/backups/$(hostname)/etc/
```

### tar — Archive and Backup
```bash
# Full system backup (excluding virtual filesystems)
sudo tar -czf /backup/system_$(date +%Y%m%d).tar.gz \
  --exclude=/proc \
  --exclude=/sys \
  --exclude=/dev \
  --exclude=/tmp \
  --exclude=/run \
  --exclude=/mnt \
  --exclude=/backup \
  /

# Incremental backup using snapshot file
tar -czf backup_full.tar.gz --listed-incremental=/tmp/snapshot.file /data/
tar -czf backup_inc1.tar.gz --listed-incremental=/tmp/snapshot.file /data/
# Restore: full first, then each incremental in order

# Restore
tar -xzf backup.tar.gz -C /restore_point/
tar -xzf backup.tar.gz --listed-incremental=/dev/null -C /restore_point/
```

### dd — Disk Imaging
```bash
# Clone entire disk to image
sudo dd if=/dev/sda of=/backup/disk.img bs=4M status=progress

# Clone to another disk
sudo dd if=/dev/sda of=/dev/sdb bs=4M status=progress

# Compressed image
sudo dd if=/dev/sda bs=4M | gzip > /backup/disk.img.gz
sudo dd if=/dev/sda bs=4M | pigz -9 > /backup/disk.img.gz   # parallel gzip

# Restore
sudo dd if=/backup/disk.img of=/dev/sda bs=4M status=progress
gunzip -c /backup/disk.img.gz | sudo dd of=/dev/sda bs=4M

# Single partition image
sudo dd if=/dev/sda1 of=/backup/sda1.img bs=4M status=progress

# Check image
file /backup/disk.img
```

### Timeshift (Desktop/Server Snapshot)
```bash
sudo apt install timeshift

# CLI usage
sudo timeshift --create --comments "Before upgrade"
sudo timeshift --list
sudo timeshift --restore --snapshot "2024-01-01_12-00-00"
sudo timeshift --delete --snapshot "2024-01-01_12-00-00"

# Config: /etc/timeshift.json
```

### BorgBackup — Deduplicating Backup
```bash
sudo apt install borgbackup

# Initialize repo
borg init --encryption=repokey /backup/borg-repo
# Save the repokey passphrase securely!

# Create backup
borg create /backup/borg-repo::myserver-{now} /home /etc /var
borg create --stats --progress /backup/borg-repo::backup-{now:%Y%m%d} /home

# List archives
borg list /backup/borg-repo

# Extract / restore
borg extract /backup/borg-repo::backup-20240101 home/alice   # specific path
borg extract /backup/borg-repo::backup-20240101               # entire archive (in current dir)
borg extract --dry-run /backup/borg-repo::backup-20240101     # simulate

# Prune old backups
borg prune --list --keep-daily=7 --keep-weekly=4 --keep-monthly=6 /backup/borg-repo

# Check integrity
borg check /backup/borg-repo
```

---

## LVM Snapshots

```bash
# Create snapshot of logical volume (instant!)
sudo lvcreate -L 5G -s -n snap_data /dev/vg_data/lv_data
# -s = snapshot, -n = name, size = max change size

# List snapshots
sudo lvs

# Mount snapshot (read-only or read-write)
sudo mount -o ro /dev/vg_data/snap_data /mnt/snapshot
# Can now safely backup from /mnt/snapshot

# Restore from snapshot
sudo umount /mnt/data                          # unmount original
sudo lvconvert --merge /dev/vg_data/snap_data  # merge back
# Reboot or reactivate volume

# Remove snapshot
sudo lvremove /dev/vg_data/snap_data
```

---

## Recovery Scenarios

### Recover Deleted Files
```bash
# Files deleted but process still has them open
lsof | grep deleted               # find deleted files still open
cp /proc/<PID>/fd/<FD> /recovery/file   # recover from /proc

# ext4: extundelete
sudo extundelete /dev/sda1 --restore-all --output-dir /recovery/

# testdisk / photorec
sudo apt install testdisk
sudo testdisk /dev/sda           # recover partitions
sudo photorec /dev/sda           # recover files by type
```

### Recover Root Password
1. Reboot
2. At GRUB menu, press `e`
3. Find line starting with `linux`, go to end
4. Add: `init=/bin/bash` (or `rw init=/bin/bash`)
5. Press F10 to boot
6. You're at root shell:
```bash
# If root filesystem is read-only:
mount -o remount,rw /

# Change password
passwd root

# Update SELinux labels if applicable
touch /.autorelabel

# Sync and reboot
sync
exec /sbin/init
# or
reboot -f
```

### Recover Broken Package Manager (Debian)
```bash
sudo dpkg --configure -a               # finish interrupted installs
sudo apt --fix-broken install          # fix broken dependencies
sudo apt install -f                    # same as above

# If dpkg database is corrupt:
sudo cp -r /var/lib/dpkg /var/lib/dpkg.bak
sudo dpkg --clear-avail
sudo dpkg --configure -a
```

### Recover Deleted /etc/passwd
```bash
# Recover from backup
cp /backup/etc/passwd /etc/passwd

# Recover from shadow using pwunconv:
pwunconv                              # merge shadow back into passwd

# Reinstall base-files (has minimal passwd):
sudo apt install --reinstall base-files

# Emergency: edit /etc/passwd manually (need to know UIDs)
# root:x:0:0:root:/root:/bin/bash
```

---

## System Rescue Checklist

### Can't Boot?
```
1. Boot from rescue/live USB
2. Mount root filesystem
3. Chroot (see Module 19)
4. Investigate:
   - dmesg output from failed boot (saved in /var/log/dmesg or journalctl -b -1)
   - Check /etc/fstab for bad entries
   - Check GRUB config
5. Fix and rebuild initramfs/GRUB
```

### Full System Restore from Backup
```bash
# 1. Boot from live USB
# 2. Partition new disk (same layout as backup)
sudo fdisk /dev/sda
sudo mkfs.ext4 /dev/sda2          # root
sudo mkfs.vfat /dev/sda1          # EFI

# 3. Mount
sudo mount /dev/sda2 /mnt
sudo mkdir /mnt/boot/efi
sudo mount /dev/sda1 /mnt/boot/efi

# 4. Restore from tar backup
sudo tar -xzf /backup/system_backup.tar.gz -C /mnt

# 5. Chroot and fix bootloader
sudo mount --bind /dev /mnt/dev
sudo mount --bind /proc /mnt/proc
sudo mount --bind /sys /mnt/sys
sudo chroot /mnt
grub-install /dev/sda
update-grub
exit

# 6. Unmount and reboot
sudo umount -R /mnt
sudo reboot
```

---

## Lab Exercises

**Exercise 1**: Create a backup of /etc with rsync.
```bash
sudo rsync -avz /etc/ /tmp/etc_backup/
ls /tmp/etc_backup/
# Simulate deletion and restore:
sudo cp /tmp/etc_backup/hostname /etc/hostname.bak
```

**Exercise 2**: Create and verify a tar backup.
```bash
sudo tar -czf /tmp/home_backup.tar.gz /home
sudo tar -tzf /tmp/home_backup.tar.gz | head -20    # list contents
sha256sum /tmp/home_backup.tar.gz > /tmp/home_backup.sha256
sha256sum -c /tmp/home_backup.sha256                 # verify integrity
```

**Exercise 3**: LVM snapshot and backup.
```bash
# (Requires LVM setup from Module 10)
sudo lvcreate -L 1G -s -n snap_root /dev/ubuntu-vg/ubuntu-lv
sudo lvs
sudo mount -o ro /dev/ubuntu-vg/snap_root /mnt/snapshot
sudo tar -czf /backup/root_snapshot.tar.gz -C /mnt/snapshot .
sudo umount /mnt/snapshot
sudo lvremove -f /dev/ubuntu-vg/snap_root
```

**Exercise 4**: Filesystem check on loop device.
```bash
dd if=/dev/zero of=/tmp/testdisk.img bs=1M count=100
mkfs.ext4 /tmp/testdisk.img
# Simulate corruption (optional: dd random bytes to it)
sudo e2fsck -n /tmp/testdisk.img      # dry run check
sudo e2fsck -f /tmp/testdisk.img      # full check
```

---

## Gotchas / Traps
- **`rsync --delete` is destructive** — always `--dry-run` first to preview what would be deleted.
- `dd` of the wrong output device destroys all data — triple-check `of=` before pressing Enter.
- LVM snapshot grows as the original volume changes — if the snapshot fills up, it becomes invalid. Size it generously.
- **Test your backups by restoring** — untested backups are not backups. Run restore drills.
- `tar` with `--exclude` patterns are relative to the archive, not absolute paths — test with `-v` first.
- After chroot recovery, always run `update-grub` AND `update-initramfs -u` — missing either can leave an unbootable system.
- `fsck` on a mounted filesystem causes **severe corruption** — unmount first, or use rescue mode.
- BorgBackup requires the passphrase to restore — store it separately from the backup (otherwise it's useless).
