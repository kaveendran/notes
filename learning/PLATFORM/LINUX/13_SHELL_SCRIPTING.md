# 13 — Shell Scripting

## Theory

### Why Bash Scripting?
- Automate repetitive admin tasks
- Chain commands into workflows
- System startup scripts, CI/CD hooks
- Portable across Linux systems

### Script Anatomy
```bash
#!/bin/bash
# Shebang: tells OS which interpreter to use
# Use /bin/bash for bash features, /bin/sh for POSIX portability

set -euo pipefail   # ALWAYS put this after the shebang

# -e: exit immediately on error
# -u: treat unset variables as error
# -o pipefail: pipe fails if any command fails
```

---

## Variables

```bash
name="Alice"              # NO spaces around =
echo "$name"              # always quote variables
echo "${name}s"           # braces: disambiguate name from surrounding text

readonly PI=3.14          # constant
local var="value"         # local to function (inside function only)

# Arithmetic
count=5
((count++))               # increment
((count += 3))
result=$((10 + count))    # arithmetic expansion
echo $((2 ** 10))         # 1024

# String operations
str="Hello, World"
echo ${#str}              # length: 13
echo ${str:0:5}           # substring: "Hello"
echo ${str/World/Linux}   # replace first: "Hello, Linux"
echo ${str//l/L}          # replace all: "HeLLo, WorLd"
echo ${str^^}             # uppercase
echo ${str,,}             # lowercase

# Default values
echo ${name:-"default"}   # use "default" if name is empty/unset
echo ${name:="default"}   # assign default if empty/unset
echo ${name:?"error msg"} # error if empty/unset
echo ${name:+"alternative"} # use alternative if set
```

---

## Arrays

```bash
# Indexed arrays
arr=("apple" "banana" "cherry")
arr[3]="date"
echo ${arr[0]}            # first element
echo ${arr[@]}            # all elements
echo ${#arr[@]}           # count
echo ${arr[@]:1:2}        # slice (index 1, 2 elements)
arr+=("elderberry")       # append

# Iterate
for item in "${arr[@]}"; do
  echo "$item"
done

# Associative arrays (bash 4+)
declare -A colors
colors["red"]="#FF0000"
colors["green"]="#00FF00"
echo ${colors["red"]}
for key in "${!colors[@]}"; do
  echo "$key = ${colors[$key]}"
done
```

---

## Conditionals

```bash
# if / elif / else
if [[ "$name" == "Alice" ]]; then
  echo "Hello Alice"
elif [[ "$name" == "Bob" ]]; then
  echo "Hello Bob"
else
  echo "Hello stranger"
fi

# Test operators (use [[ ]] not [ ])
[[ -z "$var" ]]         # empty string
[[ -n "$var" ]]         # non-empty string
[[ "$a" == "$b" ]]      # string equals
[[ "$a" != "$b" ]]      # string not equals
[[ "$a" =~ ^[0-9]+$ ]]  # regex match

[[ $n -eq 5 ]]          # numeric equal
[[ $n -ne 5 ]]          # not equal
[[ $n -lt 5 ]]          # less than
[[ $n -le 5 ]]          # less or equal
[[ $n -gt 5 ]]          # greater than
[[ $n -ge 5 ]]          # greater or equal

[[ -f /etc/passwd ]]    # file exists
[[ -d /etc ]]           # directory exists
[[ -e /etc/hosts ]]     # path exists (any type)
[[ -s file ]]           # file exists and not empty
[[ -r file ]]           # file is readable
[[ -w file ]]           # file is writable
[[ -x file ]]           # file is executable
[[ file1 -nt file2 ]]   # file1 newer than file2
[[ file1 -ot file2 ]]   # file1 older than file2

# Compound
[[ $a -gt 0 && $a -lt 10 ]]    # AND
[[ $a -lt 0 || $a -gt 10 ]]    # OR
[[ ! -f /tmp/lock ]]            # NOT

# Case statement
case "$choice" in
  start)
    echo "Starting..."
    ;;
  stop|quit)
    echo "Stopping..."
    ;;
  *)
    echo "Unknown option: $choice"
    exit 1
    ;;
esac
```

---

## Loops

```bash
# for loop
for i in 1 2 3 4 5; do
  echo "Number: $i"
done

for i in $(seq 1 10); do echo $i; done

for i in {1..10}; do echo $i; done

for i in {0..20..5}; do echo $i; done   # step by 5

for file in /etc/*.conf; do
  echo "Processing: $file"
done

# C-style for loop
for ((i=0; i<10; i++)); do
  echo $i
done

# while loop
count=0
while [[ $count -lt 5 ]]; do
  echo $count
  ((count++))
done

# Read file line by line
while IFS= read -r line; do
  echo "Line: $line"
done < /etc/hosts

# until loop (opposite of while)
until [[ -f /tmp/done.flag ]]; do
  sleep 5
  echo "Waiting..."
done

# Loop control
break       # exit loop
continue    # skip to next iteration
```

---

## Functions

```bash
greet() {
  local name="$1"           # local variable (not global)
  local greeting="${2:-Hello}"  # with default
  echo "$greeting, $name!"
  return 0                  # exit code (0-255)
}

greet "Alice"
greet "Bob" "Hi"

# Capture return value
result=$(greet "Carol")
echo "Result: $result"

# Return status
check_service() {
  systemctl is-active "$1" >/dev/null 2>&1
}

if check_service nginx; then
  echo "nginx is running"
fi
```

---

## Input / Output

```bash
# Read user input
read -p "Enter name: " username
read -s -p "Password: " password    # silent (no echo)
echo                                 # newline after silent read
read -t 10 -p "Timeout in 10s: " ans   # timeout

# Command line arguments
script_name="$0"
first_arg="$1"
second_arg="$2"
all_args="$@"
arg_count="$#"

# Validate arguments
if [[ $# -lt 2 ]]; then
  echo "Usage: $0 <source> <destination>" >&2
  exit 1
fi

# getopts (short options: -f file -v)
while getopts "f:v" opt; do
  case "$opt" in
    f) file="$OPTARG" ;;
    v) verbose=true ;;
    ?) echo "Unknown option"; exit 1 ;;
  esac
done

# Printf for formatted output
printf "%-20s %5d\n" "Item" 42
printf "%-20s %5d\n" "$name" "$count"
```

---

## Error Handling

```bash
set -euo pipefail

# Custom error handling with trap
cleanup() {
  echo "Cleaning up..." >&2
  rm -f /tmp/myapp.lock
}
trap cleanup EXIT           # runs on any exit
trap cleanup ERR            # runs on error
trap 'echo "Interrupted"' INT   # runs on Ctrl+C

# Check exit code explicitly
if ! cp source dest 2>/dev/null; then
  echo "Copy failed" >&2
  exit 1
fi

# Or using &&/||
cp source dest || { echo "Copy failed" >&2; exit 1; }

# Logging
log() {
  echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" | tee -a /var/log/myapp.log
}

log "Starting deployment"
log "ERROR: something went wrong"
```

---

## Here Documents

```bash
# Multi-line string
cat <<EOF
Line 1
Line 2
EOF

# Suppress leading tabs (indent inside script)
cat <<-EOF
	This is indented with tabs
	But output has no leading whitespace
	EOF

# No variable expansion
cat <<'EOF'
$HOME will be printed literally
EOF

# Pipe heredoc
ssh user@host <<EOF
cd /opt/app
./deploy.sh
exit
EOF
```

---

## Process Substitution

```bash
# Compare two command outputs
diff <(sort file1) <(sort file2)

# Read from command as if it were a file
while read line; do
  echo "$line"
done < <(find /etc -name "*.conf")

# Capture multiple outputs
tee >(grep ERROR > errors.log) < app.log > all.log
```

---

## Practical Script Patterns

### Lock file (prevent concurrent runs)
```bash
LOCKFILE=/tmp/myscript.lock
if ! mkdir "$LOCKFILE" 2>/dev/null; then
  echo "Script already running" >&2
  exit 1
fi
trap 'rm -rf "$LOCKFILE"' EXIT
```

### Retry with backoff
```bash
retry() {
  local max="$1"; shift
  local delay=1
  local attempt=0
  while (( attempt < max )); do
    "$@" && return 0
    ((attempt++))
    echo "Attempt $attempt failed, retrying in ${delay}s..." >&2
    sleep "$delay"
    ((delay *= 2))   # exponential backoff
  done
  return 1
}

retry 5 curl -f https://example.com
```

### Check root
```bash
require_root() {
  if [[ $EUID -ne 0 ]]; then
    echo "This script must be run as root" >&2
    exit 1
  fi
}
require_root
```

### Confirm prompt
```bash
confirm() {
  read -p "${1:-Are you sure?} [y/N] " ans
  [[ "$ans" =~ ^[yY]$ ]]
}

if confirm "Delete all logs?"; then
  rm -rf /var/log/myapp/*.log
fi
```

---

## Lab Exercises

**Exercise 1**: Write a backup script.
```bash
#!/bin/bash
set -euo pipefail

SRC="/etc"
DEST="/backup"
DATE=$(date +%Y%m%d_%H%M%S)
ARCHIVE="$DEST/etc_backup_$DATE.tar.gz"

mkdir -p "$DEST"
tar -czf "$ARCHIVE" "$SRC"
echo "Backup created: $ARCHIVE"
ls -lh "$ARCHIVE"
```

**Exercise 2**: Parse a CSV file.
```bash
#!/bin/bash
# csv: name,age,role
while IFS=, read -r name age role; do
  if [[ "$age" -gt 30 ]]; then
    printf "%-15s %-5s %s\n" "$name" "$age" "$role"
  fi
done < users.csv
```

**Exercise 3**: Service health check script.
```bash
#!/bin/bash
set -euo pipefail

SERVICES=("nginx" "sshd" "cron")

for svc in "${SERVICES[@]}"; do
  if systemctl is-active --quiet "$svc"; then
    echo "[OK] $svc is running"
  else
    echo "[FAIL] $svc is NOT running"
  fi
done
```

---

## Gotchas / Traps
- **Always `set -euo pipefail`** at the top — without it, scripts continue silently after errors.
- `[[ ]]` is bash-specific; use `[ ]` for POSIX sh. Prefer `[[ ]]` in bash scripts for regex, `==`, `&&`.
- Quoting: always quote variables `"$var"` — unquoted variables split on whitespace and glob-expand.
- `local` only works inside functions — using it in global scope is a silent no-op.
- `return` in bash functions returns exit code (0-255), NOT a value — use `echo` + `$()` to return values.
- Arithmetic: `$var + 1` is string concatenation in bash — use `$(( ))` or `(( ))`.
- `read` without `IFS=` strips leading/trailing whitespace; `IFS= read -r line` preserves it exactly.
- `for file in /path/*` doesn't fail if no files match — it passes the literal glob pattern. Use `shopt -s nullglob` to fix.
