# 14 — Security and Hardening

## Theory

### Defence in Depth
Security is layered: network perimeter → host firewall → service isolation → user privilege → audit.

No single control is sufficient. The goal is to slow attackers and detect them.

### Attack Surface Reduction Principles
1. Disable services you don't need
2. Use least privilege (minimal permissions)
3. Patch regularly
4. Monitor and alert on anomalies
5. Encrypt in transit and at rest

---

## SSH Hardening

### /etc/ssh/sshd_config Key Settings
```bash
# Disable root login
PermitRootLogin no

# Disable password auth (use keys only)
PasswordAuthentication no
ChallengeResponseAuthentication no
UsePAM yes

# Allow only specific users
AllowUsers alice bob
AllowGroups sshusers

# Change port (minor obscurity but reduces noise)
Port 2222

# Limit auth attempts
MaxAuthTries 3
MaxSessions 3

# Timeout idle sessions
ClientAliveInterval 300      # check every 5 min
ClientAliveCountMax 2        # disconnect after 2 missed checks

# Restrict crypto
Protocol 2
KexAlgorithms curve25519-sha256,diffie-hellman-group14-sha256
Ciphers aes256-gcm@openssh.com,aes128-gcm@openssh.com
MACs hmac-sha2-256,hmac-sha2-512

# Disable features you don't need
X11Forwarding no
AllowTcpForwarding no
GatewayPorts no
PermitEmptyPasswords no

# Log level
LogLevel VERBOSE
```

```bash
# Verify config before restarting
sudo sshd -t              # test config syntax
sudo systemctl reload sshd
```

### SSH Key Best Practices
```bash
# Generate strong key
ssh-keygen -t ed25519 -C "$(whoami)@$(hostname)-$(date +%Y%m%d)"

# Set correct permissions
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub

# Restrict authorized_keys entries
echo 'from="192.168.1.0/24",no-x11-forwarding,no-agent-forwarding ssh-ed25519 AAAA...' >> ~/.ssh/authorized_keys
```

---

## Fail2ban — Brute Force Protection

```bash
sudo apt install fail2ban

# /etc/fail2ban/jail.local (override jail.conf)
[DEFAULT]
bantime  = 1h
findtime = 10m
maxretry = 5
backend = systemd

[sshd]
enabled = true
port    = 22,2222
logpath = %(sshd_log)s

sudo systemctl enable --now fail2ban

# Management
sudo fail2ban-client status                    # list jails
sudo fail2ban-client status sshd              # jail status + banned IPs
sudo fail2ban-client set sshd unbanip 1.2.3.4  # unban IP
sudo fail2ban-client set sshd banip 1.2.3.4    # manually ban
```

---

## SELinux — Mandatory Access Control (RHEL/CentOS)

SELinux adds a second layer of access control beyond Unix permissions.

### Concepts
- **Domain**: Label for processes (e.g., `httpd_t`)
- **Type**: Label for files (e.g., `httpd_sys_content_t`)
- **Policy**: Rules: "httpd_t can read httpd_sys_content_t"
- **Modes**: Enforcing (blocks), Permissive (logs only), Disabled

```bash
# Check status
getenforce                          # Enforcing / Permissive / Disabled
sestatus                            # detailed status

# Change mode
sudo setenforce 1                   # set enforcing (temporary)
sudo setenforce 0                   # set permissive (temporary)
# Permanent: /etc/selinux/config
SELINUX=enforcing

# Context labels
ls -Z /var/www/html/                # file contexts
ps auxZ | grep httpd                # process contexts
id -Z                               # your current context

# Change file context
chcon -t httpd_sys_content_t /var/www/html/newfile.html
chcon -R -t httpd_sys_content_t /var/www/html/
restorecon -Rv /var/www/html/       # restore to default context from policy

# SELinux booleans (toggle behaviour)
getsebool -a                        # all booleans
getsebool httpd_can_network_connect # specific
setsebool httpd_can_network_connect on    # temporary
setsebool -P httpd_can_network_connect on # permanent

# Troubleshoot
ausearch -m avc -ts recent         # recent AVC denials
audit2why < /var/log/audit/audit.log   # explain why denied
audit2allow -a                     # suggest allow rules
```

---

## AppArmor — MAC for Debian/Ubuntu

```bash
sudo apt install apparmor apparmor-utils

# Status
sudo aa-status                     # enabled profiles
sudo apparmor_status

# Modes
sudo aa-enforce /usr/sbin/nginx   # enforce profile
sudo aa-complain /usr/sbin/nginx  # complain mode (log, don't block)
sudo aa-disable /usr/sbin/nginx   # disable profile

# Profile locations
ls /etc/apparmor.d/

# Generate profile
sudo aa-genprof /usr/local/bin/myapp   # interactive profile generator

# Logs
sudo dmesg | grep apparmor
sudo grep apparmor /var/log/syslog
sudo journalctl -k | grep apparmor
```

---

## auditd — Audit Framework

```bash
sudo apt install auditd
sudo systemctl enable --now auditd

# Audit rules
sudo auditctl -l                         # list active rules
sudo auditctl -w /etc/passwd -p rwa -k passwd_changes   # watch file
sudo auditctl -w /etc/sudoers -p rwa -k sudoers_changes
sudo auditctl -a always,exit -F arch=b64 -S execve -k commands  # log all executions
sudo auditctl -a always,exit -F arch=b64 -S open -F euid=0 -k root_opens

# Persistent rules: /etc/audit/rules.d/audit.rules
-w /etc/passwd -p rwa -k passwd_changes
-w /etc/shadow -p rwa -k shadow_changes
-a always,exit -F arch=b64 -S execve -k exec_commands

sudo systemctl restart auditd

# Querying logs
ausearch -k passwd_changes             # search by key
ausearch -m LOGIN -ts today            # login events today
ausearch -ua 1001                      # by user ID
ausearch -f /etc/shadow                # by file
aureport                               # summary report
aureport --login                       # login report
aureport --auth                        # auth report
aureport --file                        # file access report
```

---

## File Integrity — AIDE / Tripwire

```bash
sudo apt install aide

# Initialize baseline database
sudo aideinit                           # creates /var/lib/aide/aide.db.new
sudo mv /var/lib/aide/aide.db.new /var/lib/aide/aide.db

# Check integrity
sudo aide --check                       # compare current state vs baseline
# Reports: Added/Removed/Changed files

# Update database after legitimate changes
sudo aide --update
sudo mv /var/lib/aide/aide.db.new /var/lib/aide/aide.db

# Automate: run aide --check nightly via cron/systemd timer
```

---

## System Hardening Checklist

### 1. Minimal Installation
```bash
# List installed packages
dpkg --get-selections | grep -v deinstall  # Debian
rpm -qa                                      # RHEL
# Remove anything not needed
sudo apt purge telnet rsh xinetd nis tftp
```

### 2. Disable Unused Services
```bash
systemctl list-units --type=service --state=running
sudo systemctl disable --now bluetooth
sudo systemctl disable --now cups      # if no printer needed
```

### 3. Network Hardening (sysctl)
```bash
# /etc/sysctl.d/99-hardening.conf
net.ipv4.ip_forward = 0               # disable routing (unless router)
net.ipv4.conf.all.send_redirects = 0  # no ICMP redirects
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.tcp_syncookies = 1           # SYN flood protection
net.ipv4.conf.all.log_martians = 1    # log spoofed packets
kernel.randomize_va_space = 2         # ASLR: full randomization
kernel.dmesg_restrict = 1             # restrict dmesg to root
fs.suid_dumpable = 0                  # no core dumps for SUID programs

sudo sysctl -p /etc/sysctl.d/99-hardening.conf
```

### 4. Password Policy
```bash
# /etc/security/pwquality.conf
minlen = 14
minclass = 4
maxrepeat = 3
dcredit = -1
ucredit = -1
lcredit = -1
ocredit = -1

# /etc/login.defs
PASS_MAX_DAYS 90
PASS_MIN_DAYS 1
PASS_WARN_AGE 14
```

### 5. SUID/SGID Audit
```bash
find / -type f \( -perm /4000 -o -perm /2000 \) -ls 2>/dev/null
# Remove SUID from binaries you don't need it on:
sudo chmod u-s /usr/bin/at          # example
```

### 6. World-Writable Files
```bash
find / -xdev -type f -perm -0002 2>/dev/null
find / -xdev -type d -perm -0002 2>/dev/null
```

### 7. Unowned Files
```bash
find / -xdev \( -nouser -o -nogroup \) 2>/dev/null
```

---

## Lab Exercises

**Exercise 1**: Harden SSH configuration.
```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
sudo sed -i 's/#PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sudo sed -i 's/#MaxAuthTries.*/MaxAuthTries 3/' /etc/ssh/sshd_config
sudo sshd -t && sudo systemctl reload sshd
```

**Exercise 2**: Find all SUID binaries.
```bash
find / -perm /4000 -type f 2>/dev/null | while read f; do
  echo "$f: $(ls -la $f)"
done
```

**Exercise 3**: Set up basic auditd rules.
```bash
sudo auditctl -w /etc/passwd -p rwa -k passwd_mod
sudo auditctl -w /etc/shadow -p rwa -k shadow_mod
sudo auditctl -l
# Trigger an event:
sudo cat /etc/shadow
ausearch -k shadow_mod
```

**Exercise 4**: Apply network hardening sysctl.
```bash
sudo sysctl net.ipv4.tcp_syncookies
sudo sysctl -w net.ipv4.tcp_syncookies=1
sudo sysctl kernel.randomize_va_space
```

---

## Gotchas / Traps
- **Test SSH config in a second session before disconnecting** — a bad sshd_config can lock you out.
- SELinux `restorecon` is the cure for 90% of SELinux denials after copying files.
- `setenforce 0` (permissive) is for debugging only — never leave production systems in permissive.
- `fail2ban` and `iptables` rules can conflict — check the ordering of rules after enabling fail2ban.
- AppArmor profiles must be loaded per-boot unless in `/etc/apparmor.d/` and enabled.
- AIDE baseline must be created AFTER the system is clean — initialising after compromise defeats the purpose.
- `sysctl net.ipv4.ip_forward = 0` breaks containers and VMs that need routing — check before applying in container hosts.
