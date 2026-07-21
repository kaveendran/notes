# 10 — Storage and Disks

## Theory

### Disk Abstraction Layers
```
Physical Disk (HDD/SSD/NVMe)
    └── Partition Table (MBR or GPT)
        └── Partitions (/dev/sda1, /dev/sda2)
            └── Physical Volumes (LVM) or direct filesystems
                └── Volume Groups (LVM)
                    └── Logical Volumes (LVM)
                        └── Filesystem (ext4, xfs, btrfs)
                            └── Mount Point (/var, /home, /data)
```

### Device Naming
| Device | Type |
|--------|------|
| `/dev/sda` | SCSI/SATA disk (first) |
| `/dev/sdb` | SCSI/SATA disk (second) |
| `/dev/nvme0n1` | NVMe disk |
| `/dev/nvme0n1p1` | NVMe partition 1 |
| `/dev/sda1` | SATA disk 1, partition 1 |
| `/dev/vda` | Virtual disk (KVM/Xen) |
| `/dev/mmcblk0` | SD card |
| `/dev/md0` | Software RAID device |
| `/dev/mapper/vg-lv` | LVM logical volume |

### Partition Tables
- **MBR (Master Boot Record)**: Max 4 primary partitions, max 2TB disk
- **GPT (GUID Partition Table)**: Unlimited partitions, supports disks > 2TB, required for UEFI

---

## Viewing Disk Information

```bash
lsblk                          # block device tree
lsblk -f                       # include filesystem type + UUID
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT

blkid                          # UUID, filesystem type, label
blkid /dev/sda1               # specific device

fdisk -l                       # partition table (MBR + GPT)
fdisk -l /dev/sda              # specific disk
parted -l                      # list all partition tables (supports GPT)
gdisk -l /dev/sda              # GPT-specific tool

df -h                          # disk usage by mountpoint
df -hT                         # include filesystem type
df -i                          # inode usage
du -sh /var/*                  # size of each item in /var
```

---

## Partitioning

### fdisk (MBR/GPT)
```bash
sudo fdisk /dev/sdb            # interactive partitioning
# Commands inside fdisk:
# m = help
# p = print partition table
# n = new partition
# d = delete partition
# t = change partition type (82=swap, 83=Linux, 8e=LVM, fd=RAID)
# w = write and exit
# q = quit without saving
```

### parted (GPT preferred)
```bash
sudo parted /dev/sdb           # interactive
sudo parted /dev/sdb mklabel gpt               # create GPT table
sudo parted /dev/sdb mkpart primary ext4 0% 100%  # single partition
sudo parted /dev/sdb mkpart primary ext4 0% 50%
sudo parted /dev/sdb mkpart primary ext4 50% 100%
sudo parted /dev/sdb print     # show
sudo parted /dev/sdb rm 1      # remove partition 1
```

---

## Filesystems

```bash
# Format partitions
mkfs.ext4 /dev/sdb1                    # ext4
mkfs.xfs /dev/sdb1                     # XFS
mkfs.btrfs /dev/sdb1                   # Btrfs
mkfs.vfat /dev/sdb1                    # FAT32
mkfs.ext4 -L "mylabel" /dev/sdb1      # with label

# Check/repair
fsck /dev/sdb1                         # check (run on UNMOUNTED fs)
fsck -y /dev/sdb1                      # auto-yes to fixes
e2fsck -p /dev/sdb1                   # ext4 check, auto-fix non-destructive
xfs_repair /dev/sdb1                  # XFS repair

# Tune ext4
tune2fs -l /dev/sda1                  # show metadata
tune2fs -L "newlabel" /dev/sda1       # set label
tune2fs -m 1 /dev/sda1               # set reserved space to 1% (default 5%)

# Resize
resize2fs /dev/sda1                   # resize ext4 to fill partition (after partition expansion)
xfs_growfs /mount/point               # grow XFS (must be mounted)
```

---

## Mounting

```bash
# Manual mount
sudo mount /dev/sdb1 /mnt/data
sudo mount -t ext4 /dev/sdb1 /mnt/data         # specify type
sudo mount -o ro /dev/sdb1 /mnt/data            # read-only
sudo mount -o remount,rw /mnt/data              # remount as read-write
sudo mount --bind /source /dest                  # bind mount

# Unmount
sudo umount /mnt/data
sudo umount /dev/sdb1
sudo umount -l /mnt/data                         # lazy (when busy)
sudo umount -f /mnt/data                         # force

# List mounts
mount
cat /proc/mounts
findmnt
findmnt /mnt/data                               # what is mounted there?
```

### /etc/fstab — Persistent Mounts
```bash
cat /etc/fstab
# Format: <device> <mountpoint> <type> <options> <dump> <pass>
# <dump>: 0=no backup, 1=backup
# <pass>: 0=no check, 1=check first (root), 2=check after root

UUID=abc-123  /data    ext4  defaults          0  2
UUID=def-456  swap     swap  sw                0  0
//server/share /mnt/nas cifs credentials=/etc/samba/creds,_netdev 0 0

# Get UUID
blkid /dev/sdb1

# Test fstab without reboot
sudo mount -a               # mount all fstab entries not yet mounted
sudo systemctl daemon-reload
```

### Common Mount Options
| Option | Effect |
|--------|--------|
| `defaults` | rw, suid, dev, exec, auto, nouser, async |
| `ro` | read-only |
| `rw` | read-write |
| `noexec` | prevent execution of binaries |
| `nosuid` | ignore SUID bits |
| `noatime` | don't update access times (performance) |
| `_netdev` | wait for network before mounting |
| `nofail` | don't fail boot if device not present |

---

## LVM — Logical Volume Manager

LVM adds a flexible layer between physical disks and filesystems.

```
Physical Volumes (PV)  → Volume Group (VG)  → Logical Volumes (LV)
/dev/sdb1 + /dev/sdc1  →    vg_data         →  lv_data (ext4)
                                              →  lv_logs (xfs)
```

### Setup LVM
```bash
# 1. Create Physical Volumes
sudo pvcreate /dev/sdb1 /dev/sdc1
pvdisplay                              # show PVs
pvs                                    # brief

# 2. Create Volume Group
sudo vgcreate vg_data /dev/sdb1 /dev/sdc1
vgdisplay vg_data
vgs

# 3. Create Logical Volumes
sudo lvcreate -L 50G -n lv_data vg_data     # 50GB fixed size
sudo lvcreate -l 100%FREE -n lv_data vg_data  # use all remaining space
lvdisplay /dev/vg_data/lv_data
lvs

# 4. Create filesystem on LV
sudo mkfs.ext4 /dev/vg_data/lv_data

# 5. Mount
sudo mount /dev/vg_data/lv_data /mnt/data
```

### LVM Expansion
```bash
# Extend LV
sudo lvextend -L +20G /dev/vg_data/lv_data       # add 20GB
sudo lvextend -l +100%FREE /dev/vg_data/lv_data   # use all free VG space
sudo resize2fs /dev/vg_data/lv_data               # resize ext4 to match

# Extend VG (add disk)
sudo pvcreate /dev/sdd1
sudo vgextend vg_data /dev/sdd1

# Snapshot
sudo lvcreate -L 5G -s -n snap_data /dev/vg_data/lv_data
# Restore from snapshot
sudo lvconvert --merge /dev/vg_data/snap_data

# Remove LV
sudo lvremove /dev/vg_data/lv_data
sudo vgremove vg_data
sudo pvremove /dev/sdb1
```

---

## Swap

```bash
# Create swap file
sudo dd if=/dev/zero of=/swapfile bs=1M count=2048   # 2GB
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# Create swap partition
sudo fdisk /dev/sdb           # partition type 82 (Linux swap)
sudo mkswap /dev/sdb1
sudo swapon /dev/sdb1

# View swap
swapon --show
free -h

# Persistent: add to /etc/fstab
/swapfile  none  swap  sw  0  0

# Swappiness: how aggressively kernel uses swap (0-100)
cat /proc/sys/vm/swappiness           # default 60
sudo sysctl vm.swappiness=10          # prefer RAM (good for SSDs)
echo "vm.swappiness=10" | sudo tee /etc/sysctl.d/99-swap.conf
```

---

## RAID (Software)

```bash
# Create RAID 1 (mirror)
sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb /dev/sdc

# Check status
cat /proc/mdstat
sudo mdadm --detail /dev/md0

# Save config
sudo mdadm --detail --scan | sudo tee -a /etc/mdadm/mdadm.conf
sudo update-initramfs -u

# Remove a failing disk
sudo mdadm --manage /dev/md0 --fail /dev/sdb
sudo mdadm --manage /dev/md0 --remove /dev/sdb

# Add replacement
sudo mdadm --manage /dev/md0 --add /dev/sdd
```

---

## Lab Exercises

**Exercise 1**: Inspect all disks and partitions.
```bash
lsblk -f
sudo fdisk -l
blkid
```

**Exercise 2**: Create and mount a filesystem on a loop device (safe, no real disk needed).
```bash
dd if=/dev/zero of=/tmp/disk.img bs=1M count=100   # 100MB fake disk
sudo losetup -f /tmp/disk.img                        # attach loop device
losetup -l                                           # find the loop device name (e.g. /dev/loop0)
sudo mkfs.ext4 /dev/loop0
sudo mkdir -p /mnt/looptest
sudo mount /dev/loop0 /mnt/looptest
df -h /mnt/looptest
echo "hello" | sudo tee /mnt/looptest/test.txt
sudo umount /mnt/looptest
sudo losetup -d /dev/loop0
```

**Exercise 3**: Check reserved space and reduce it.
```bash
sudo tune2fs -l /dev/sda1 | grep -i reserved
sudo tune2fs -m 1 /dev/sda1           # set to 1% (saves space on large disks)
```

**Exercise 4**: Monitor disk I/O.
```bash
iostat -x 2 5                         # extended I/O stats every 2s, 5 times
iotop                                  # live per-process I/O (requires root)
```

---

## Gotchas / Traps
- **Never run `fsck` on a mounted filesystem** — can cause severe corruption.
- After extending a partition with `fdisk`/`parted`, you STILL need to run `resize2fs` (ext4) or `xfs_growfs` (xfs) to expand the filesystem.
- `/etc/fstab` errors can make the system unbootable. Always test with `sudo mount -a` first.
- `lvextend` does NOT automatically resize the filesystem — run `resize2fs` after.
- LVM LV path is `/dev/vg_name/lv_name` OR `/dev/mapper/vg_name-lv_name` — both work.
- Swap file must have permissions `600` — if world-readable, `swapon` will refuse.
- `dd` of the wrong output device destroys all data on that disk instantly.
- GPT disks don't work with `fdisk` on older systems — use `gdisk` or `parted` instead.
