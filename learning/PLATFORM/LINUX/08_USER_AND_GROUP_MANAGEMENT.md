# 08 — User and Group Management

## Theory

### User Identity
Every process runs as a **UID** (User ID). Linux maps UIDs to names via `/etc/passwd`.

| UID Range | Type |
|-----------|------|
| 0 | root (superuser) |
| 1-999 | System/service accounts |
| 1000+ | Regular human users |

### Key Files
| File | Content |
|------|---------|
| `/etc/passwd` | Users: name, UID, GID, home, shell |
| `/etc/shadow` | Hashed passwords + expiry (root-only) |
| `/etc/group` | Groups: name, GID, members |
| `/etc/gshadow` | Group passwords (rare) |
| `/etc/sudoers` | sudo rules |
| `/etc/login.defs` | Default UID/GID ranges, password policy |

### /etc/passwd Format
```
username:x:UID:GID:GECOS:home_dir:shell
alice:x:1001:1001:Alice Smith:/home/alice:/bin/bash
```
- `x` = password is in `/etc/shadow`
- GECOS = full name, phone (rarely used)

### /etc/shadow Format
```
username:$hash:lastchange:mindays:maxdays:warndays:inactive:expire:reserved
alice:$6$salt$hash...:19000:0:90:7:::
```
- `$6$` = SHA-512 hash algorithm

---

## User Management

```bash
# Create user
useradd alice                           # create with defaults
useradd -m alice                        # create + home directory
useradd -m -s /bin/bash alice           # specify shell
useradd -m -G sudo,docker alice         # add to groups
useradd -u 1500 alice                   # specific UID
useradd -r service_account             # system account (no home, low UID)
useradd -d /data/alice alice            # custom home dir
useradd -e 2024-12-31 alice            # account expiry date

# Better alternative on Debian/Ubuntu:
adduser alice                           # interactive, creates home, sets password

# Set/change password
passwd alice                            # set password (as root)
passwd                                  # change own password
echo "alice:newpass" | chpasswd        # non-interactive (scripting)
openssl passwd -6 "mypass"             # generate SHA-512 hash

# Modify user
usermod -s /bin/zsh alice              # change shell
usermod -aG docker alice               # add to group (MUST use -a)
usermod -G docker alice                # REPLACES all groups (dangerous!)
usermod -d /new/home -m alice         # move home directory
usermod -l newname alice              # rename user
usermod -L alice                       # lock account
usermod -U alice                       # unlock account
usermod -e "" alice                    # remove expiry
usermod -e 2025-01-01 alice           # set expiry

# Delete user
userdel alice                          # delete (keeps home dir)
userdel -r alice                       # delete + remove home dir + mail
```

---

## Group Management

```bash
# Create group
groupadd devs                          # create group
groupadd -g 2000 devs                 # specific GID

# Modify group
groupmod -n developers devs           # rename group
groupmod -g 2001 devs                 # change GID

# Delete group
groupdel devs                          # delete group

# Add user to group (two ways)
usermod -aG devs alice                # via usermod
gpasswd -a alice devs                 # via gpasswd

# Remove user from group
gpasswd -d alice devs

# Set group password (rarely used)
gpasswd devs

# Group administration
groupmems -g devs -l                  # list members
groups alice                           # groups alice belongs to
id alice                               # UID, GID, all groups
id                                     # your own IDs
```

---

## Switching Users

```bash
su -                        # switch to root (full login environment)
su - alice                  # switch to alice
su alice                    # switch to alice (no environment reset)
su -c "command" alice       # run single command as alice

sudo -i                     # interactive root shell (recommended over su -)
sudo -u alice command       # run as alice
sudo -l                     # list your sudo permissions
sudo -ll                    # verbose list
```

---

## Password and Account Policy

```bash
# View account aging info
chage -l alice              # list aging info
chage -M 90 alice           # max password age (90 days)
chage -m 7 alice            # min password age (7 days)
chage -W 14 alice           # warn 14 days before expiry
chage -E 2025-06-30 alice  # account expires
chage -d 0 alice            # force password change on next login

# System-wide defaults: /etc/login.defs
PASS_MAX_DAYS   90
PASS_MIN_DAYS   7
PASS_WARN_AGE   14
UID_MIN         1000
UID_MAX         60000
```

### PAM — Pluggable Authentication Modules
PAM controls how authentication works. Config lives in `/etc/pam.d/`.

```bash
ls /etc/pam.d/              # per-service PAM config
cat /etc/pam.d/sshd         # SSH auth rules
cat /etc/pam.d/common-auth  # shared auth stack (Debian)

# Key PAM modules:
# pam_unix.so    - standard password auth
# pam_pwquality.so - password strength
# pam_faillock.so - account lockout after failures
# pam_limits.so  - enforce /etc/security/limits.conf
# pam_env.so     - set environment variables
```

### Password Quality (pam_pwquality)
```bash
cat /etc/security/pwquality.conf
# minlen = 12
# minclass = 3      # require 3 of: upper, lower, digit, symbol
# maxrepeat = 3     # no more than 3 repeated chars
# dcredit = -1      # require at least 1 digit
# ucredit = -1      # require at least 1 uppercase
```

---

## Inspecting User Info

```bash
id                          # current user's UID, GID, groups
id alice                    # specific user
whoami                      # just the username
who                         # who is logged in
w                           # who is logged in + what they're doing
last                        # login history
last alice                  # alice's login history
lastlog                     # last login for every user
lastb                       # bad (failed) login attempts
finger alice                # user info (if installed)
```

---

## Lab Exercises

**Exercise 1**: Create a user with proper settings.
```bash
sudo useradd -m -s /bin/bash -G sudo testuser
sudo passwd testuser
id testuser
ls -la /home/testuser/
```

**Exercise 2**: Group management for a team.
```bash
sudo groupadd webteam
sudo useradd -m -G webteam webdev1
sudo useradd -m -G webteam webdev2
groups webdev1
cat /etc/group | grep webteam
```

**Exercise 3**: Password policy enforcement.
```bash
sudo chage -l root           # view root's password aging
sudo chage -M 90 testuser   # set 90-day max password age
sudo chage -l testuser
```

**Exercise 4**: Find all users with login shells.
```bash
grep -v '/nologin\|/false' /etc/passwd | awk -F: '{print $1, $7}'
```

**Exercise 5**: Audit locked and expired accounts.
```bash
awk -F: '$2 ~ /^!/ {print $1, "LOCKED"}' /etc/shadow
awk -F: '$8 != "" && $8 < systime()/86400 {print $1, "EXPIRED"}' /etc/shadow
```

---

## Gotchas / Traps
- `usermod -G group user` REPLACES all supplementary groups — always use `-aG` to append.
- Group membership changes require the user to **log out and back in** to take effect in a running session (or use `newgrp devs` to temporarily switch primary group).
- `userdel -r` deletes the home directory permanently — make sure to back up first.
- `/etc/shadow` is only readable by root — `passwd` uses SUID to access it.
- `su -` vs `su`: the `-` resets the environment (PATH, HOME, etc.) to root's profile. Without `-`, you keep the current user's environment.
- PAM configuration errors can lock you out of the system — always test in a second SSH session before closing the first.
- System accounts (UID < 1000) typically have `/sbin/nologin` or `/bin/false` as shell — do not accidentally set a real shell on them.
