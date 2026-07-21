# 04 — File Operations

## Theory

### Core Philosophy
In Linux, file operations are the foundation of everything. Every configuration change, log analysis, and deployment script revolves around creating, reading, moving, and finding files.

---

## Creating Files and Directories

```bash
touch file.txt                  # create empty file / update timestamp
touch -t 202401010000 file.txt  # set specific timestamp

mkdir mydir                     # create directory
mkdir -p /a/b/c                 # create parent dirs as needed
mkdir -m 700 secrets            # create with specific permissions

> file.txt                      # create/truncate file via redirection
printf "" > file.txt            # same
```

---

## Copying Files

```bash
cp source dest                  # copy file
cp -r source/ dest/             # copy directory recursively
cp -a source/ dest/             # archive: preserve permissions, timestamps, symlinks
cp -u source dest               # copy only if source is newer
cp -v source dest               # verbose output
cp -i source dest               # prompt before overwrite
cp --preserve=all src dst       # preserve everything (owner, timestamps, xattrs)
```

---

## Moving and Renaming

```bash
mv file.txt /tmp/               # move file
mv oldname.txt newname.txt      # rename
mv dir1/ dir2/                  # rename/move directory
mv -i source dest               # prompt before overwrite
mv -n source dest               # never overwrite
mv -v source dest               # verbose
```

---

## Deleting Files

```bash
rm file.txt                     # delete file
rm -f file.txt                  # force (no error if missing, no prompt)
rm -r directory/                # delete directory recursively
rm -rf directory/               # force recursive delete (DANGEROUS)
rmdir emptydir/                 # delete only if empty
```

> **Warning**: `rm -rf /` or `rm -rf /*` is catastrophic. Many distros protect `/` from `rm -rf --no-preserve-root`.

---

## Viewing File Contents

```bash
cat file.txt                    # print whole file
cat -n file.txt                 # with line numbers
cat -A file.txt                 # show non-printing chars (tabs=^I, newline=$)

less file.txt                   # paginate (q=quit, /=search, n=next, G=end)
more file.txt                   # older paginator (forward only)

head file.txt                   # first 10 lines
head -n 20 file.txt             # first 20 lines
tail file.txt                   # last 10 lines
tail -n 20 file.txt             # last 20 lines
tail -f /var/log/syslog         # follow live updates
tail -F /var/log/syslog         # follow even if file rotates

wc file.txt                     # word count: lines words chars
wc -l file.txt                  # count lines only
wc -c file.txt                  # byte count
```

---

## Finding Files

### find — the swiss army knife
```bash
find /etc -name "*.conf"                    # by name pattern
find /home -user alice                      # by owner
find /var -size +100M                       # larger than 100MB
find /tmp -mtime -1                         # modified in last 24h
find /tmp -mmin -60                         # modified in last 60 min
find / -perm /4000                          # SUID files
find / -type l -xtype l                     # dangling symlinks
find /etc -name "*.conf" -not -name "*.d"  # exclude pattern

# Execute action on results
find /tmp -name "*.log" -delete                      # delete found files
find /tmp -name "*.sh" -exec chmod +x {} \;         # run command on each
find /tmp -name "*.sh" -exec chmod +x {} +          # batch (faster)
find /tmp -name "*.log" | xargs rm                   # pipe to xargs
find /etc -name "*.conf" -exec grep -l "ServerName" {} \;   # search inside
```

### locate — indexed fast search
```bash
updatedb                        # update the index (run as root)
locate nginx.conf               # instant search across whole filesystem
locate -i nginx                 # case-insensitive
locate -c nginx                 # count matches only
```

### which / whereis / type
```bash
which python3                   # path of executable in $PATH
whereis python3                 # binary + man + source paths
type -a ls                      # show all matches (alias, builtin, binary)
```

---

## Searching Inside Files

```bash
grep "error" /var/log/syslog             # find lines with "error"
grep -i "error" /var/log/syslog          # case-insensitive
grep -n "error" /var/log/syslog          # show line numbers
grep -r "ServerName" /etc/nginx/         # recursive search in directory
grep -l "ServerName" /etc/nginx/*.conf   # only show filenames
grep -c "error" /var/log/syslog          # count matching lines
grep -v "debug" /var/log/syslog          # invert: lines NOT matching
grep -A 3 "error" file.txt               # 3 lines After match
grep -B 3 "error" file.txt               # 3 lines Before match
grep -C 3 "error" file.txt               # 3 Context lines (before+after)
grep -E "error|fail|crit" file.txt       # extended regex (OR)
grep -P "\d{3}-\d{4}" file.txt           # Perl-compatible regex
grep -w "fail" file.txt                  # whole word only
grep --color "error" file.txt            # highlight matches
```

---

## Archiving and Compression

```bash
# tar — tape archive
tar -cvf archive.tar dir/           # create archive
tar -czvf archive.tar.gz dir/       # create + gzip compress
tar -cjvf archive.tar.bz2 dir/      # create + bzip2 compress
tar -cJvf archive.tar.xz dir/       # create + xz compress (best ratio)
tar -tvf archive.tar.gz             # list contents without extracting
tar -xvf archive.tar.gz             # extract to current dir
tar -xvf archive.tar.gz -C /dest/  # extract to specific dir
tar -xvf archive.tar.gz file.txt   # extract single file

# Compress/Decompress
gzip file.txt              # compress → file.txt.gz (original deleted)
gzip -k file.txt           # keep original
gzip -d file.txt.gz        # decompress
gunzip file.txt.gz         # same
bzip2 file.txt             # compress with bzip2
xz file.txt                # compress with xz

# zip
zip archive.zip file1 file2
zip -r archive.zip dir/
unzip archive.zip
unzip -l archive.zip       # list without extracting
unzip archive.zip -d /dest/
```

---

## File Comparison and Differences

```bash
diff file1 file2                    # line differences
diff -u file1 file2                 # unified diff (patch format)
diff -r dir1/ dir2/                 # recursive directory diff
vimdiff file1 file2                 # side-by-side in vim
comm file1 file2                    # lines unique to each / common (sorted input)

md5sum file                         # MD5 checksum
sha256sum file                      # SHA256 checksum
sha256sum -c checksums.sha256       # verify checksums
```

---

## Lab Exercises

**Exercise 1**: Create a directory tree and populate it.
```bash
mkdir -p /tmp/project/{src,docs,tests}
touch /tmp/project/src/{main.py,utils.py}
touch /tmp/project/docs/README.md
ls -R /tmp/project/
```

**Exercise 2**: find with actions.
```bash
# Create test files with different ages
touch /tmp/old.log
touch -d "5 days ago" /tmp/old.log   # backdate it

# Find and delete files older than 3 days
find /tmp -name "*.log" -mtime +3 -exec ls -la {} \;
find /tmp -name "*.log" -mtime +3 -delete
```

**Exercise 3**: Search inside config files.
```bash
grep -rn "PermitRootLogin" /etc/ssh/
grep -r "Listen" /etc/apache2/ 2>/dev/null || grep -r "listen" /etc/nginx/
```

**Exercise 4**: Archive and verify.
```bash
tar -czvf /tmp/project.tar.gz /tmp/project/
tar -tvf /tmp/project.tar.gz
sha256sum /tmp/project.tar.gz > /tmp/project.tar.gz.sha256
sha256sum -c /tmp/project.tar.gz.sha256
```

**Exercise 5**: Find the top 5 largest files in /var.
```bash
find /var -type f -printf "%s %p\n" 2>/dev/null | sort -rn | head -5
```

---

## Gotchas / Traps
- `rm -rf ./*` is safer than `rm -rf *` — the `./` prevents argument starting with `-`.
- `cp -r` copies symlinks as symlinks by default; use `-a` to copy entire tree faithfully.
- `find . -delete` deletes files AND empty directories — be careful.
- `locate` is fast but stale — it searches the index built by `updatedb` (usually runs nightly).
- `diff` exit code: 0=same, 1=different, 2=error — useful in scripts.
- `tar` flag order matters in old syntax: `tar cvf` not `tar -cvf` (both work in modern tar).
- Piping to `xargs` breaks on filenames with spaces — use `find -print0 | xargs -0` instead.
