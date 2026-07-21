# 06 — Text Processing

## Theory

Linux text processing is the art of building pipelines. Each command does one thing; compose them with pipes `|` to do anything.

### The Pipeline Model
```
Input → transform → transform → transform → Output
cat file | grep "error" | awk '{print $5}' | sort | uniq -c | sort -rn
```

---

## grep — Search / Filter Lines

```bash
grep "pattern" file                # lines containing pattern
grep -i "error" file               # case-insensitive
grep -n "error" file               # show line numbers
grep -v "debug" file               # invert: lines NOT matching
grep -c "error" file               # count matching lines
grep -l "error" *.log              # list files with matches
grep -r "TODO" src/                # recursive
grep -E "error|warn|crit" file     # extended regex (alternation)
grep -P "^\d{4}-\d{2}" file        # Perl regex
grep -w "fail" file                # whole word only
grep -A 2 -B 2 "error" file       # 2 lines before and after
grep -o "pattern" file             # print only matched part
grep -m 5 "error" file             # stop after 5 matches
grep --color=always "error" file | less -R  # colorized pager
```

### Regex Basics (ERE with -E)
```
.        any character
*        zero or more of preceding
+        one or more
?        zero or one
^        start of line
$        end of line
[abc]    character class
[^abc]   negated class
{3}      exactly 3
{2,5}    2 to 5
\b       word boundary (in -P)
(a|b)    alternation
```

---

## sed — Stream Editor (Transform Lines)

### Syntax: `sed 'ADDRESS COMMAND' file`

```bash
sed 's/old/new/' file              # replace first occurrence per line
sed 's/old/new/g' file            # replace ALL occurrences per line
sed 's/old/new/gi' file           # case-insensitive global replace
sed -n '5p' file                  # print line 5 only (-n suppresses all)
sed -n '5,10p' file               # print lines 5-10
sed '5d' file                     # delete line 5
sed '/pattern/d' file             # delete lines matching pattern
sed '/^$/d' file                  # delete empty lines
sed 's/^/  /' file                # indent every line by 2 spaces
sed 's/ *$//' file                # strip trailing whitespace
sed -n '/START/,/END/p' file     # print between two patterns
sed 's/\t/    /g' file            # replace tabs with 4 spaces
sed -i 's/foo/bar/g' file         # edit file in-place
sed -i.bak 's/foo/bar/g' file     # in-place + backup as file.bak
sed '/pattern/a\new line' file    # append line after match
sed '/pattern/i\new line' file    # insert line before match
```

---

## awk — Pattern + Action (Column Processing)

### Syntax: `awk 'PATTERN { ACTION }' file`

```bash
awk '{print $1}' file             # print first column (space-delimited)
awk '{print $NF}' file            # last column
awk '{print $1, $3}' file         # columns 1 and 3
awk -F: '{print $1}' /etc/passwd  # colon-delimited (usernames)
awk -F, '{print $2}' data.csv     # CSV second column

awk 'NR==5' file                  # print line number 5
awk 'NR>=5 && NR<=10' file        # lines 5-10
awk '/error/' file                # lines matching pattern
awk '!/debug/' file               # lines NOT matching
awk '/START/,/END/' file          # between patterns

awk '{sum += $3} END {print sum}' file           # sum column 3
awk 'END {print NR}' file                         # count lines
awk '{count[$1]++} END {for(k in count) print k, count[k]}' file  # frequency count

awk -F: '$3 >= 1000 {print $1}' /etc/passwd      # non-system users
awk '{if ($3 > 100) print $1, "high"; else print $1, "low"}' file

# BEGIN/END blocks
awk 'BEGIN{print "Start"} {print} END{print "Done"}' file
```

---

## cut — Extract Columns

```bash
cut -d: -f1 /etc/passwd           # field 1, colon delimiter
cut -d, -f2,4 data.csv            # fields 2 and 4
cut -c1-10 file                   # characters 1-10
cut -c5- file                     # from character 5 to end
cut -d' ' -f1-3 file              # first 3 space-delimited fields
```

---

## sort — Sort Lines

```bash
sort file                         # alphabetical sort
sort -r file                      # reverse sort
sort -n file                      # numeric sort
sort -k2 file                     # sort by column 2
sort -k2,2n file                  # sort by column 2 numerically
sort -t: -k3 -n /etc/passwd       # sort passwd by UID
sort -u file                      # unique (remove duplicates)
sort -h file                      # human-readable sizes (10K, 2G)
sort file | uniq                  # remove duplicates (sort first!)
sort file | uniq -c               # count occurrences
sort file | uniq -d               # show only duplicates
sort file | uniq -u               # show only unique lines
```

---

## tr — Translate Characters

```bash
tr 'a-z' 'A-Z' < file             # lowercase to uppercase
tr -d '\n' < file                  # delete newlines
tr -s ' ' < file                   # squeeze multiple spaces into one
tr -d '[:punct:]' < file           # delete punctuation
echo "hello" | tr 'el' 'ip'       # translate: hippi
tr '\t' ',' < tab.txt             # tabs to commas
```

---

## wc — Word Count

```bash
wc file                           # lines words chars
wc -l file                        # lines only
wc -w file                        # words only
wc -c file                        # bytes
wc -m file                        # characters (multibyte-aware)
ls /etc | wc -l                   # count files in /etc
```

---

## head / tail — First/Last Lines

```bash
head -n 5 file                    # first 5 lines
tail -n 5 file                    # last 5 lines
tail -n +3 file                   # from line 3 onwards (skip first 2)
head -c 100 file                  # first 100 bytes
tail -f /var/log/syslog           # follow live
tail -F /var/log/syslog           # follow + reopen on rotation
```

---

## xargs — Build Commands from Input

```bash
cat urls.txt | xargs curl -O       # download each URL
find . -name "*.log" | xargs rm    # delete found files
find . -name "*.py" | xargs grep "TODO"  # search inside found files
echo "one two three" | xargs -n1 echo   # one arg per line
find . -print0 | xargs -0 rm      # handle filenames with spaces
cat hosts.txt | xargs -I{} ssh {} uptime  # SSH to each host
xargs -P4 -n1 command < input.txt  # 4 parallel executions
```

---

## tee — Split Output

```bash
command | tee output.txt          # write to file AND stdout
command | tee -a output.txt       # append
command | tee file1 file2         # write to multiple files
command | tee output.txt | grep "error"  # chain further
```

---

## Other Useful Text Tools

```bash
# paste — merge lines from files side by side
paste file1 file2                  # tab-separated columns
paste -d, file1 file2              # comma-separated

# join — join on common field (files must be sorted)
join file1 file2

# column — format as table
mount | column -t
cat /etc/passwd | column -t -s:

# rev — reverse characters in line
echo "hello" | rev                 # olleh

# tac — reverse file (cat backwards)
tac file.txt                       # last line first

# nl — number lines
nl file.txt

# strings — extract printable strings from binary
strings /bin/ls | grep "^--"

# od — octal dump (inspect binary)
od -c file
xxd file | head                    # hex dump

# iconv — convert character encoding
iconv -f UTF-8 -t ASCII//TRANSLIT input.txt -o output.txt
```

---

## Lab Exercises

**Exercise 1**: Parse /etc/passwd to list all users with shell.
```bash
awk -F: '$7 !~ /nologin|false/ {print $1, $7}' /etc/passwd
```

**Exercise 2**: Find the 5 most common words in a file.
```bash
cat /var/log/syslog | tr -s ' ' '\n' | tr '[:upper:]' '[:lower:]' | sort | uniq -c | sort -rn | head -5
```

**Exercise 3**: Extract all IP addresses from a log file.
```bash
grep -oP '\b\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}\b' /var/log/auth.log | sort | uniq -c | sort -rn
```

**Exercise 4**: Replace config values in-place with backup.
```bash
sed -i.bak 's/^#PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
diff /etc/ssh/sshd_config.bak /etc/ssh/sshd_config
```

**Exercise 5**: Build a log analysis pipeline.
```bash
# Count HTTP status codes from nginx access log
awk '{print $9}' /var/log/nginx/access.log | sort | uniq -c | sort -rn
```

---

## Gotchas / Traps
- `sed -i` on macOS requires `sed -i ''` (empty string arg) — Linux `sed -i` works without it.
- `awk` field separator `-F` applies to the input; output separator is `OFS`.
- `sort | uniq` is redundant — `sort -u` does both — but `uniq -c` requires sorted input.
- `cut` does NOT handle multiple spaces as one delimiter; use `awk` instead for that.
- `xargs` breaks on filenames with spaces/newlines — always use `find -print0 | xargs -0`.
- `grep -P` (Perl regex) is not available on all systems (use `grep -E` for portability).
- `sed 's/foo/bar'` only replaces the FIRST occurrence per line — add `g` flag to replace all.
