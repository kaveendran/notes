# 19 — Boot Process

## Theory

### Full Boot Sequence
```
Power On
    ↓
BIOS / UEFI (firmware)
    ↓ finds boot device
Boot Loader (GRUB2)
    ↓ loads kernel + initrd
Linux Kernel
    ↓ hardware init, mounts initrd
initramfs (early userspace)
    ↓ mounts real root filesystem
systemd (PID 1)
    ↓ starts services, targets
Login prompt
```

### BIOS vs UEFI
| Feature | BIOS | UEFI |
|---------|------|------|
| Age | Legacy (1975) | Modern (2000s) |
| Partition table | MBR | GPT |
| Boot partition | MBR sector | EFI System Partition (ESP) |
| Max disk size | 2TB | 9.4 ZB |
| Boot loading | 512-byte bootloader | UEFI applications (.efi) |
| Secure Boot | No | Yes |

---

## GRUB2 — Boot Loader

### GRUB Configuration
```bash
# Config files
cat /etc/default/grub               # main GRUB settings (editable)
ls /etc/grub.d/                     # scripts that generate grub.cfg
cat /boot/grub/grub.cfg             # generated config (DON'T EDIT DIRECTLY)

# Key settings in /etc/default/grub:
GRUB_DEFAULT=0                      # default menu entry (0=first)
GRUB_TIMEOUT=5                      # seconds before auto-boot
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"  # kernel parameters
GRUB_CMDLINE_LINUX=""               # kernel params for all entries

# After editing /etc/default/grub:
sudo update-grub                     # regenerate /boot/grub/grub.cfg (Debian)
sudo grub2-mkconfig -o /boot/grub2/grub.cfg  # RHEL
```

### GRUB Management
```bash
# Install GRUB to disk
sudo grub-install /dev/sda           # install to MBR
sudo grub-install --target=x86_64-efi --efi-directory=/boot/efi  # UEFI

# Verify GRUB installation
sudo grub-install --dry-run /dev/sda

# EFI boot entries
efibootmgr                           # list EFI boot entries
efibootmgr -v                        # verbose
efibootmgr -n 0002                   # set next boot entry
efibootmgr -o 0000,0001,0002         # set boot order
efibootmgr -a -L "Ubuntu" -l '\EFI\ubuntu\shimx64.efi'  # add entry
efibootmgr -b 0002 -B               # delete entry
```

### GRUB Rescue Mode
If GRUB breaks, boot to GRUB command line and manually load:
```grub
# At GRUB prompt:
ls                              # list devices: (hd0,gpt1), (hd0,msdos1)
ls (hd0,gpt2)/                  # explore partition
set root=(hd0,gpt2)
linux /boot/vmlinuz-6.1.0 root=/dev/sda2 ro quiet
initrd /boot/initrd.img-6.1.0
boot
```

---

## Kernel Parameters

Kernel parameters are passed at boot by GRUB. They tune kernel behaviour.

```bash
# View current parameters
cat /proc/cmdline

# Common parameters:
# root=/dev/sda1    — root filesystem device
# ro                — mount root read-only initially
# quiet             — suppress boot messages
# splash            — show splash screen
# init=/bin/bash    — bypass init (emergency access)
# single            — boot into single-user mode
# nomodeset         — disable GPU kernel mode setting (for display issues)
# mem=4G            — limit usable RAM
# maxcpus=2         — limit CPU count
# console=ttyS0     — console on serial port

# Add parameter temporarily: edit at GRUB menu (press 'e', edit, F10 to boot)
# Add permanently: edit GRUB_CMDLINE_LINUX_DEFAULT in /etc/default/grub
```

---

## initramfs — Early Userspace

The initramfs (initial RAM filesystem) is a compressed archive loaded into RAM. It contains just enough tools to:
1. Load necessary drivers
2. Set up LVM/RAID/encryption
3. Mount the real root filesystem
4. Hand off to systemd

```bash
# View contents
lsinitramfs /boot/initrd.img-$(uname -r)   # Debian
lsinitrd /boot/initramfs-$(uname -r).img   # RHEL

# Rebuild initramfs (after updating kernel modules, adding drivers, etc.)
sudo update-initramfs -u                    # Debian (update current)
sudo update-initramfs -u -k all            # Debian (all kernels)
sudo dracut --force                         # RHEL
sudo dracut --force /boot/initramfs-$(uname -r).img $(uname -r)  # RHEL specific
```

---

## systemd Boot Sequence

After initramfs hands off:
```
systemd reads: /lib/systemd/system/ and /etc/systemd/system/
↓
Activates default.target (usually graphical.target or multi-user.target)
↓
Activates dependencies via Wants= and Requires=
↓
Starts services in parallel (huge improvement over SysV init)
```

```bash
# View boot dependency chain
systemctl get-default                       # default target
systemctl list-dependencies multi-user.target

# Boot analysis
systemd-analyze                             # total boot time
systemd-analyze blame                       # per-unit time
systemd-analyze critical-chain             # critical path
systemd-analyze verify /etc/systemd/system/myapp.service  # validate unit file
```

---

## Rescue and Emergency Modes

### Boot into Rescue Mode
At GRUB menu: press `e`, find line with `linux`, add `systemd.unit=rescue.target` at end, press F10.

Or add to GRUB permanently temporarily:
```bash
# At GRUB menu, press 'e':
# Find the linux line and add:
# systemd.unit=rescue.target
# OR for more minimal:
# systemd.unit=emergency.target
# Press F10 to boot
```

### Recovery Targets
```bash
# Single-user / rescue
sudo systemctl isolate rescue.target          # from running system

# Emergency (root filesystem only, readonly)
sudo systemctl isolate emergency.target

# To return to normal
sudo systemctl default                        # switch to default target
```

### Chroot Recovery (when system won't boot)
Boot from a Live CD/USB, then:
```bash
# 1. Mount the broken system
sudo mount /dev/sda2 /mnt                         # root partition
sudo mount /dev/sda1 /mnt/boot/efi               # EFI partition (UEFI)

# 2. Bind system dirs
sudo mount --bind /dev /mnt/dev
sudo mount --bind /proc /mnt/proc
sudo mount --bind /sys /mnt/sys
sudo mount --bind /run /mnt/run

# 3. Chroot
sudo chroot /mnt

# Now you're inside the broken system:
update-grub          # fix GRUB
apt install --reinstall linux-image-amd64   # reinstall kernel
passwd root          # reset root password
exit

# 4. Unmount
sudo umount -R /mnt
```

---

## SysV Init (Legacy)

Older systems used SysV init with runlevels and `/etc/init.d/` scripts.

```bash
# Runlevels (SysV)
# 0 = halt
# 1 = single-user
# 2 = multi-user (Debian: no network)
# 3 = multi-user (RHEL: with network)
# 5 = graphical
# 6 = reboot

runlevel                             # current runlevel
init 3                               # switch to runlevel 3

# Service management (old style)
/etc/init.d/nginx start
/etc/init.d/nginx stop
/etc/init.d/nginx restart
/etc/init.d/nginx status

# service command (wrapper for init.d or systemd)
service nginx start
service nginx status
```

---

## Lab Exercises

**Exercise 1**: Inspect boot parameters.
```bash
cat /proc/cmdline
systemd-analyze
systemd-analyze blame | head -20
```

**Exercise 2**: Explore initramfs contents.
```bash
lsinitramfs /boot/initrd.img-$(uname -r) | head -50
# Find which modules are included:
lsinitramfs /boot/initrd.img-$(uname -r) | grep "\.ko"
```

**Exercise 3**: Modify GRUB timeout.
```bash
sudo cp /etc/default/grub /etc/default/grub.bak
sudo sed -i 's/GRUB_TIMEOUT=.*/GRUB_TIMEOUT=3/' /etc/default/grub
sudo update-grub
cat /boot/grub/grub.cfg | grep "set timeout"
```

**Exercise 4**: Check boot dependency chain.
```bash
systemctl list-dependencies multi-user.target --all | head -40
systemctl get-default
```

**Exercise 5**: Boot time critical path.
```bash
systemd-analyze critical-chain
systemd-analyze plot > /tmp/boot.svg
# Open boot.svg in a browser to see the visual waterfall chart
```

---

## Gotchas / Traps
- **Never edit `/boot/grub/grub.cfg` directly** — it's generated. Edit `/etc/default/grub` and run `update-grub`.
- `update-initramfs -u` must be run after adding new kernel modules or drivers to ensure they're included at boot.
- UEFI systems: if GRUB is installed wrong (wrong `--target`), system won't boot. Use rescue USB.
- `systemctl isolate rescue.target` requires root — if sudo is broken, you need physical/console access.
- `init=/bin/bash` boots to a root shell — dangerous, but useful for password recovery. Root filesystem is read-only: `mount -o remount,rw /` to make changes.
- The `quiet` kernel parameter suppresses boot messages — remove it to see what's happening during a boot issue.
- Chroot recovery: forgetting to mount `/proc`, `/dev`, `/sys` causes tools to fail with cryptic errors inside chroot.
