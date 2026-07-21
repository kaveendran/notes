# 05 — Permissions and Ownership

## Theory

### Permission Model
Every file has:
- An **owner** (user)
- A **group**
- A set of **permission bits**

```
-rwxr-x--- 1 alice devs 4096 Jan 1 10:00 script.sh
│││││││││
│││││││││└── Other: --- (no permission)
││││││└──── Group: r-x (read, execute only)
│││└──────── Owner: rwx (read, write, execute)
││└───────── Sticky/SGID/SUID bits
│└────────── File type (- = regular, d = dir, l = link)
```

### Permission Bits
| Bit | Files | Directories |
|-----|-------|------------|
| r (4) | read file content | list directory contents |
| w (2) | modify file content | create/delete files inside |
| x (1) | execute as program | traverse (cd into) directory |

### Numeric (Octal) Notation
```
7 = rwx = 4+2+1
6 = rw- = 4+2
5 = r-x = 4+1
4 = r-- = 4
0 = --- = 0

Example: 755 = owner:rwx group:r-x other:r-x
         644 = owner:rw- group:r-- other:r--
         600 = owner:rw- group:--- other:---
         700 = owner:rwx group:--- other:---
```

### Special Bits
| Bit | Octal | On Files | On Directories |
|-----|-------|----------|---------------|
| SUID | 4xxx | Run as file owner (e.g., passwd runs as root) | (ignored) |
| SGID | 2xxx | Run as file group | New files inherit group |
| Sticky | 1xxx | (ignored) | Only owner can delete their files (e.g., /tmp) |

```bash
ls -l /usr/bin/passwd    # -rwsr-xr-x (s = SUID set)
ls -l /tmp               # drwxrwxrwt (t = sticky bit)
```

---

## chmod — Change Permissions

### Symbolic Mode
```bash
chmod u+x script.sh          # add execute for owner
chmod g-w file.txt           # remove write for group
chmod o=r file.txt           # set other to read only
chmod a+r file.txt           # add read for all (a = ugo)
chmod u+x,g+r,o-rwx file    # multiple changes
chmod -R 755 /var/www/       # recursive
```

### Numeric Mode
```bash
chmod 755 script.sh          # rwxr-xr-x
chmod 644 config.txt         # rw-r--r--
chmod 600 ~/.ssh/id_rsa      # rw------- (private key!)
chmod 700 ~/.ssh/            # rwx------
chmod 1777 /tmp              # sticky bit + rwxrwxrwx
chmod 4755 program           # SUID + rwxr-xr-x
chmod 2755 dir/              # SGID directory
chmod u+s program            # set SUID symbolically
chmod g+s dir/               # set SGID symbolically
chmod +t /tmp                # set sticky bit
```

---

## chown and chgrp — Change Ownership

```bash
chown alice file.txt             # change owner
chown alice:devs file.txt        # change owner and group
chown :devs file.txt             # change group only
chown -R alice:devs /var/www/    # recursive
chgrp devs file.txt              # change group only
```

---

## umask — Default Permission Mask

`umask` defines which bits are **removed** from new file/directory permissions.

```
Default file permissions: 666 (rw-rw-rw-)
Default dir  permissions: 777 (rwxrwxrwx)
umask 022:
  Files: 666 - 022 = 644 (rw-r--r--)
  Dirs:  777 - 022 = 755 (rwxr-xr-x)
```

```bash
umask                       # show current umask (e.g., 0022)
umask 027                   # set umask (group no write, other nothing)
umask -S                    # symbolic display: u=rwx,g=rx,o=
```

Set persistent umask in `~/.bashrc` or `/etc/profile`.

---

## ACLs — Access Control Lists

Standard Unix permissions are coarse (owner/group/other). ACLs allow per-user/per-group permissions.

```bash
# Check if ACL is enabled on filesystem
mount | grep acl
tune2fs -l /dev/sda1 | grep "Default mount"

# Get ACLs
getfacl file.txt

# Set ACLs
setfacl -m u:bob:rw file.txt          # give bob read+write
setfacl -m g:devs:rx /var/www/        # give devs group read+execute
setfacl -m o::- file.txt              # remove all other permissions
setfacl -R -m g:devs:rx /var/www/    # recursive
setfacl -x u:bob file.txt             # remove ACL entry for bob
setfacl -b file.txt                   # remove ALL ACLs

# Default ACLs (inherited by new files/dirs inside)
setfacl -d -m g:devs:rx /shared/     # default ACL on directory
```

When a file has ACLs, `ls -l` shows `+` at end of permissions: `-rw-rw-r--+`

---

## sudo — Privilege Escalation

```bash
sudo command                    # run command as root
sudo -u alice command           # run as alice
sudo -i                         # interactive root login shell
sudo -s                         # root shell in current environment
sudo -l                         # list what you can sudo
sudo !!                         # re-run last command with sudo
visudo                          # edit /etc/sudoers safely
```

### /etc/sudoers Syntax
```
# Who     Where     As whom     Command
alice     ALL=(ALL)  ALL         # alice can do anything
bob       ALL=(ALL)  NOPASSWD: /usr/bin/apt  # no password for apt
%devs     ALL=(ALL)  ALL         # group devs
alice     ALL=(root) /bin/systemctl restart nginx  # specific command
```

Use `visudo` — never edit `/etc/sudoers` directly. Syntax errors can lock you out.

---

## Lab Exercises

**Exercise 1**: Understand permission bits.
```bash
touch /tmp/testperm
ls -l /tmp/testperm          # -rw-r--r--
chmod 700 /tmp/testperm
ls -l /tmp/testperm          # -rwx------
chmod 644 /tmp/testperm
ls -l /tmp/testperm          # -rw-r--r--
```

**Exercise 2**: Set up a shared group directory.
```bash
sudo groupadd myteam
sudo mkdir /shared/project
sudo chown root:myteam /shared/project
sudo chmod 2775 /shared/project       # SGID + rwxrwxr-x
# Now any file created in /shared/project inherits myteam group
ls -la /shared/project
```

**Exercise 3**: Test sticky bit on /tmp.
```bash
ls -ld /tmp                           # should show 't'
sudo -u anotheruser touch /tmp/theirfile 2>/dev/null || echo "Need another user"
# Only owner of file or root can delete files in sticky dir
```

**Exercise 4**: Find all SUID/SGID files (security audit).
```bash
find / -perm /4000 -type f 2>/dev/null | head -20   # SUID
find / -perm /2000 -type f 2>/dev/null | head -20   # SGID
```

**Exercise 5**: ACL for fine-grained access.
```bash
touch /tmp/acltest.txt
setfacl -m u:$USER:rw /tmp/acltest.txt
getfacl /tmp/acltest.txt
ls -l /tmp/acltest.txt                # notice the + sign
```

---

## Gotchas / Traps
- `chmod -R 777 /var/www` is a common mistake — never do this in production. It makes all files executable too.
- `umask` is **subtracted** from defaults — it's not added to permissions.
- SUID on shell scripts is **ignored** by the kernel for security reasons.
- `visudo` must be used for sudoers — a syntax error in `/etc/sudoers` will prevent ALL sudo access.
- `chown` requires root; `chgrp` requires being in the group or being root.
- File permission `w` does NOT let you delete a file — you need `w` on the **parent directory**.
- ACLs are silently ignored if the filesystem is mounted without `acl` option (though many distros enable it by default with ext4).
